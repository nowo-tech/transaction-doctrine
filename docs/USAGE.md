# Usage

## Table of contents

- [Run a unit of work](#run-a-unit-of-work)
- [Behaviour after a failure](#behaviour-after-a-failure)
  - [The host's entity manager: forHostEntityManager() (1.6.0)](#the-hosts-entity-manager-forhostentitymanager-160)
- [Wiring in a bundle](#wiring-in-a-bundle)
- [Standard Symfony host and DDD / hexagonal host](#standard-symfony-host-and-ddd--hexagonal-host)
- [FrankenPHP worker mode](#frankenphp-worker-mode)
- [Write units (1.3.0)](#write-units-130)
  - [Programmatic API](#programmatic-api)
    - [A bundle's own entity manager (1.7)](#a-bundles-own-entity-manager-17)
  - [Controllers: `#[AsWriteUnit]`](#controllers-aswriteunit)
  - [Messenger middleware](#messenger-middleware)
  - [Replays and the host's entities (1.8)](#replays-and-the-hosts-entities-18)
  - [Request memos between attempts (1.4.0)](#request-memos-between-attempts-140)
- [Lock-conflict answer: 409 + Retry-After](#lock-conflict-answer-409--retry-after)
  - [Exception-mapping and response hooks](#exception-mapping-and-response-hooks)
  - [Bundles that answer in their own shape](#bundles-that-answer-in-their-own-shape)
  - [Conflict codes: CONFLICT_001 and CONFLICT_002 (1.5.0)](#conflict-codes-conflict_001-and-conflict_002-150)
  - [Request commit watermark (1.6.0)](#request-commit-watermark-160)
  - [The X-Conflict-Code header (1.6.0)](#the-x-conflict-code-header-160)
  - [Framework-free conflict types (1.10)](#framework-free-conflict-types-110)
- [How bundles comply with REQ-RUNTIME-003 using transaction-doctrine](#how-bundles-comply-with-req-runtime-003-using-transaction-doctrine)
- [Worker connection hygiene](#worker-connection-hygiene)
- [Outermost-commit epoch per connection (1.9)](#outermost-commit-epoch-per-connection-19)
- [Host-flush probe (1.9)](#host-flush-probe-19)
- [Private entity manager kit (1.9)](#private-entity-manager-kit-19)

## Run a unit of work

```php
use Nowo\TransactionDoctrine\DoctrineTransactionRunner;

// A manager the bundle owns (its own manager name / connection)
$runner = DoctrineTransactionRunner::forEntityManager($ownManager, $managerRegistry, 'my_bundle');
$runner->run(fn () => $orders->get($id)->pay($amount));   // begin, run, flush, commit
```

`forEntityManager()` is **only for entity managers the bundle owns**: after any storage failure (a unique violation,
a deadlock, a lost connection) it closes and resets the manager through the registry **even when it is still open**.
With the host's manager (the `default` one, shared with the application) use `forHostEntityManager()`
([below](#the-hosts-entity-manager-forhostentitymanager-160)), which replaces the manager only when it is closed.

## Behaviour after a failure

After **any** failure the runner leaves neither a poisoned connection nor pending changes:

- the levels it opened are **rolled back** to the entry level; the connection is **closed only when that rollback
  fails** (after a MySQL / MariaDB deadlock in a nested transaction the server dropped the savepoints, so
  `ROLLBACK TO SAVEPOINT` fails with 1305 and DBAL would keep the nesting level up). An ordinary failure, such as a
  validation exception, keeps session state: variables, `GET_LOCK()`, PostgreSQL advisory locks;
- the entity manager has **no pending changes** from the failed operation, and a shared, host-owned manager is
  disturbed only as much as that requires:

  | Failure | Entity manager after the failure |
  |---------|----------------------------------|
  | Storage failure (a DBAL / driver error in the chain), or the ORM closed the manager | Closed and reset through the registry; cleared when no registry is given (its state cannot be trusted) |
  | Domain failure after the operation flushed inside the runner's transaction, or re-hydrated an entity that was already managed (`refresh()`, a proxy initialised) | **Cleared** (same instance): the identity map holds rolled-back data |
  | Domain failure that left changes pending (persist, remove, a changed entity) | **Cleared** (same instance) |
  | Domain failure otherwise (a refusal) | Every entity that **entered the identity map during the run** (loaded, or a `getReference()` proxy) is **detached**, since it may hold rows or values the rollback undid; the caller's other entities stay managed. If that detach cascades (`cascade: ['detach']`) into a caller's entity, the manager is **cleared** instead, so no caller entity silently drops out alone |

  The runner watches the run through a `postFlush` / `postLoad` listener attached for that run only (removed in
  `finally`), and snapshots the identity map when the run starts (a walk over the identity map on every `run()` of
  the entity manager variant; about 3 ms for 50,000 managed entities); on a refusal it compares the identity map with
  that snapshot.

  **Pending-change check.** Scheduled insertions, deletions, orphan removals and collection changes are checked
  first; only when there are none does the runner call `UnitOfWork::computeChangeSets()`. That call scans the whole
  identity map and, through cascade-persist associations, persists new entities it reaches: their `prePersist`
  callbacks run, and generated ids (sequences, UUIDs) may be assigned. A caller's not-yet-persisted draft reachable
  that way counts as pending, so a refusal then clears it too. A unit of work that cannot compute its change sets
  counts as pending.

  **Nested runs.** A `run()` inside another one shares the caller's unit of work, and the pending-change check cannot
  tell the caller's changes from the inner run's: a nested domain failure that clears the manager **discards the
  caller's pending changes too**. After catching a failure from a nested `run()`, do not continue the same unit of
  work: let the failure propagate, or re-load and redo the work. (With DBAL 3's emulated nesting the caller's
  transaction is also marked rollback-only, so its commit fails.)

  Nothing the failed operation persisted is committed by a later flush, `run()` or request (with FrankenPHP and kernel
  reset off, the manager lives across requests). Clearing or resetting a shared manager detaches the caller's
  entities and discards its own pending changes, as `EntityManager::wrapInTransaction()` does: after a failed `run()`
  keep using the caller's entities only when the failure was a refusal that left nothing pending.

The table above is the contract of `forEntityManager()`, **for entity managers the bundle owns**. With the host
application's manager use `forHostEntityManager()` (next section).

### The host's entity manager: forHostEntityManager() (1.6.0)

**`forEntityManager()` is for bundle-owned entity managers; use `forHostEntityManager()` for the host's.**
`forEntityManager()` closes and resets an open manager after any storage failure, and clears it after some domain
failures. On the host's manager that breaks REQ-RUNTIME-003 rule 2 ("never reset or clear the host's EntityManager"):
the host's own entities are detached and its pending changes discarded behind its back.

```php
// The bundle's own manager (a dedicated connection / manager name): may be cleared or reset after a failure.
$runner = DoctrineTransactionRunner::forEntityManager($ownManager, $managerRegistry, 'my_bundle');

// The host's manager (the default one, shared with the application): never cleared or reset while open.
$runner = DoctrineTransactionRunner::forHostEntityManager($entityManager, $managerRegistry, 'default');
```

Both flush the manager before the commit and repair the connection the same way.

**The host's manager must be clean when `run()` starts** (audit TA3-6). If it has pending changes (scheduled
insertions, updates or deletions, orphan removals, after `UnitOfWork::computeChangeSets()`), `run()` throws
`LogicException` (`DoctrineTransactionRunner::HOST_PENDING_MESSAGE`) before opening a transaction and the unit never
runs: a flush inside the unit (or the runner's own) would carry the host's work into a transaction that may roll back,
and it would be lost with the run. The host flushes or clears its work first. The check costs one
`computeChangeSets()` per `run()`: it scans the identity map and cascade-persists new entities it reaches, as
`flush()` would.

Orphan removals count since 1.9.2 (audit XD-1): `clear()` or `removeElement()` on an inverse one-to-many with
`orphanRemoval`, or an inverse one-to-one with `orphanRemoval` set to `null`, schedules only the orphan's removal (no
update, no collection change), and the run's flush would delete those rows. Both are refused like any other pending
change; the host's own `flush()` still deletes them.

After a failure
`forHostEntityManager()`:

| Manager after the failure | What the runner does |
|---------------------------|----------------------|
| Closed (the ORM closed it, for example a lock wait timeout in the flush) | Replaced through the registry (`resetManager()`; a closed manager is unusable anyway). Without a registry it is left for the host, and `WorkerConnectionHygiene` resets it at the next request |
| Open, any failure (storage or domain) | **Never closed, cleared or reset.** Only what the failed run brought in is forgotten: entities that entered the identity map during the run (loaded, `getReference()` proxies, flushed and rolled back) and new entities scheduled for insertion during the run. They are detached **without cascading into the caller's entities** (a `cascade: ['detach']` association never detaches a host entity), removed from the caller's initialized collections (a clean collection is clean again), and a caller's to-one pointing at one gets its original value back. A later flush by the host therefore cannot write the rolled-back entities, and the identity map does not serve their rows |

That is all it covers. Entities the caller managed before the run keep **any other change the operation made to
them** (a field, an element removed from a collection, a value flushed and rolled back). When caller entities still have pending
changes after the failure, the runner logs a notice (`entities` = how many); it cannot tell the host's own edits from
the run's. Write the unit so it does not modify the host's entities, or `refresh()` them after a failure.

Transient failures (1213, 1205, MariaDB 1020, SQLSTATE 40001 / 40P01 / 55P03, any DBAL `RetryableException`) become
`TransientStorageFailure` with the storage error as `previous`; anything else is rethrown unchanged. A 1305 lost
savepoint is transient only through the deadlock it carries: on its own (an implicit commit dropped the savepoints)
it is rethrown. A connection lost during the commit is not transient (unknown outcome).

Supports `doctrine/dbal ^3.8.2 || ^4.0`; the entity manager variant works with ORM 2.20+ and 3.x. CI runs the unit
and real-database suites on DBAL 4 + ORM 3, DBAL 3 + ORM 3 and DBAL 3 + ORM 2. With savepoints (DBAL 4, or DBAL 3
with `setNestTransactionsWithSavepoints(true)`) a nested leftover is closed when its `ROLLBACK TO SAVEPOINT` fails.
With DBAL 3's emulated nesting (the DBAL 3 default) a nested rollback issues no SQL and only marks the transaction
rollback-only: the repairer therefore rolls such leftovers back level by level (the real level-1 `ROLLBACK` clears the
flag) and never closes them. The rollback-only flag (also set by `Connection::setRollbackOnly()`) survives
`Connection::close()` on DBAL 3 and DBAL 4, and only a level-1 `ROLLBACK` clears it: whenever the repairer closes a
connection whose transaction was rollback-only (or with emulated nesting), it then begins and rolls back every level
that `BEGIN` opened, to clear the flag (1.7.2: on DBAL 4 and with savepoints too). With auto-commit disabled the
reconnect opens level 1 itself, so two levels are rolled back and DBAL opens level 1 again. If the server is still
unreachable then, the runner clears a stale flag right after its own outermost `BEGIN` (auto-commit on), so the next
run commits. Register the runner under **your own service id** and alias
`TransactionRunnerInterface` to it only when the interface is not defined yet, so a host's retrying adapter wins.

Also exported: `TransientFailureClassifier`, `TransientFailureKind`, `ConnectionRepairer` (the same logic as
`nowo-tech/doctrine-deadlock-retry-bundle` 3.0, which could depend on this package instead of carrying a copy).

## Wiring in a bundle

The runner is the default a bundle uses when the host wires no adapter of its own. Register it under **your own
service id** and alias `Nowo\TransactionContract\TransactionRunnerInterface` to it only when the interface is not
defined yet, so a host's retrying adapter (for example `nowo-tech/doctrine-deadlock-retry-bundle` 3.0) wins.

```php
use Nowo\TransactionDoctrine\DoctrineTransactionRunner;

// DBAL only
$runner = DoctrineTransactionRunner::forConnection($connection);

// The bundle's own entity manager; the registry and manager name let the runner reset it after a failure
$runner = DoctrineTransactionRunner::forEntityManager($ownManager, $managerRegistry, 'my_bundle');

// The host's entity manager (1.6.0): never cleared or reset while open, replaced only when closed
$runner = DoctrineTransactionRunner::forHostEntityManager($entityManager, $managerRegistry, 'default');
```

## Standard Symfony host and DDD / hexagonal host

- **Standard Symfony host:** the bundle that depends on this package builds the runner from the default entity
  manager (or its own) and the `doctrine` registry.
- **DDD / hexagonal host:** application code depends only on `TransactionRunnerInterface` from
  `nowo-tech/transaction-contract` (no Doctrine types); this package is the infrastructure adapter behind it.

## FrankenPHP worker mode

The runner is `readonly` and keeps no state between calls; the per-run observer is attached to the entity manager's
event manager for one run and removed in `finally`. With kernel reset off the entity manager lives across requests,
which is why a failed run never leaves pending changes behind (see the table above).

## Write units (1.3.0)

A **write unit** is one host-level unit of work (a controller action, a consumed message, a command step) that is
**replayed after a lock conflict**: a deadlock (MySQL / MariaDB 1213, PostgreSQL 40P01), a lock wait timeout (1205,
PostgreSQL 55P03) or a serialization failure (PostgreSQL 40001, MariaDB 1020; default since 1.5.0) by default. The conflict is found anywhere in the failure's previous chain (a bundle runner's
`TransientStorageFailure` included) or inside a Messenger `HandlerFailedException`; the kind comes from
`TransientFailureClassifier`.

- At most `max_attempts` attempts (3), with a **full-jitter** pause between two of them: uniform between `floor_ms`
  and `min(cap_ms, base_ms × 2^(attempt − 1))` (20–100 ms, then 20–200 ms).
- Between two attempts the transaction levels the unit left open are rolled back (`ConnectionRepairer`), closed
  entity managers are reset and open ones cleared (`DoctrineStateRepairer`; one that managed entities before `run()`
  is restored instead, 1.8, see below): an attempt never sees what the failed one
  loaded.
- **Outermost unit only:** when any connection of the registry is already inside a transaction (the caller's or an
  outer unit's), the work runs once and a failure propagates unchanged, because the database may have rolled back the
  caller's whole transaction. A `ConcurrencyConflict` of an inner unit, even wrapped (in the previous chain or inside
  a Messenger `HandlerFailedException`), is never replayed again by an outer one.
- **Pending changes:** when an open entity manager already holds unflushed work before the first attempt (a caller's
  edits or `persist()` calls, or since 1.9.2 a managed orphan removal: `clear()` on an inverse one-to-many with
  `orphanRemoval`, an inverse one-to-one with `orphanRemoval` set to `null`), the work runs once without replay:
  clearing the manager would lose them silently.
- **A replay keeps what the caller loaded (1.8):** an open entity manager that already managed entities before
  `run()` is never cleared between attempts; see [Replays and the host's entities](#replays-and-the-hosts-entities-18).
  A manager that managed nothing before `run()` is still cleared. (Before 1.8 every open manager was cleared, so the
  caller's entities were detached afterwards.)
- **Messenger wrappers:** a `HandlerFailedException` (or `DelayedMessageHandlingException`) is replayed only when
  **every** wrapped exception is a replayable conflict and no handler already succeeded (`HandledStamp`); a domain
  error next to a deadlock goes out unchanged, so the failure transport and `ErrorDetailsStamp` keep the real error.
- The last conflict becomes `ConcurrencyConflict` (a `TransientStorageFailure` of the contract, so existing handlers
  keep working; `attempts`, `kind`, `retryAfterSeconds()`, the storage error as previous, a constant client-safe
  message). Any other failure is rethrown unchanged at once.
- The work must be **replayable**: it loads what it changes itself and keeps side effects (mails, messages, pushes)
  until after its commit, the same contract as a Messenger retry.
- **A unit must commit at most once, or be idempotent as a whole.** A replay runs the whole unit again: what an
  earlier commit of the failed attempt wrote, and the side effects that followed it, would happen twice. With
  **commit detection** (`commit_detection: true`, the default with the bundle: a DBAL middleware tagged
  `doctrine.middleware` feeds a `CommitLedger`), a failed attempt that already committed (a `COMMIT`, or a write
  statement outside a transaction) is **not replayed**: the conflict is rethrown at once as a `ConcurrencyConflict`
  with `committed: true`. It is still answered **409**, but never as a safe retry: **no `Retry-After`**, the JSON code
  `concurrency_conflict_partial` (`<json_error>_partial`) and the text "Part of your change may have been saved …
  Reload before trying again." with a *Reload* link; formatters see `ConflictResponseContext::$committed` and a null
  `retryAfterSeconds`. In a Messenger worker it goes out wrapped in an `UnrecoverableMessageHandlingException`, so the
  transport does not retry it and the message lands in the failure transport. Without the bundle, pass a
  `CommitLedger` to `WriteUnit` and add `new CommitTrackingMiddleware($ledger)` to your DBAL configuration's
  middlewares, or keep to one commit per unit.
- **What commit detection sees, and its limits.** Counted: every successful `COMMIT`; outside a transaction, every
  statement that does not start with `SELECT`, `SHOW`, `SET`, `EXPLAIN` (except `EXPLAIN ANALYZE`, which runs the
  statement), `DESCRIBE` or `PRAGMA`; any SQL string holding several statements (a `;` before the trailing
  whitespace); and on MySQL / MariaDB the statements that commit implicitly even inside a transaction (`CREATE`,
  `ALTER`, `DROP`, `TRUNCATE`, `RENAME`, `LOCK` / `UNLOCK`, `GRANT` / `REVOKE`, `BEGIN`, `START TRANSACTION`,
  `ANALYZE`, `OPTIMIZE`, `REPAIR`, `FLUSH`…). **Not seen:** a `SELECT` that calls a writing function or stored
  routine, and anything run through the raw PDO / mysqli handle (`getNativeConnection()`), which bypasses DBAL. Counting
  too much only cancels a replay; keep writes that the ledger cannot see out of write units.
- **One retry layer:** use a write unit **or** another retry (for example `nowo-tech/doctrine-deadlock-retry-bundle`'s
  retry service or its retrying flush), not both nested: the inner retry rethrows the raw deadlock after its own
  attempts and the outer unit replays it again, multiplying the attempts.

### Programmatic API

```php
use Nowo\TransactionDoctrine\WriteUnit\WriteUnit;
use Nowo\TransactionDoctrine\WriteUnit\WriteUnitInterface;
use Nowo\TransactionDoctrine\WriteUnit\WriteUnitPolicy;

// Symfony: autowire WriteUnitInterface (service nowo_transaction_doctrine.write_unit).
// Plain PHP: new WriteUnit($managerRegistry, new WriteUnitPolicy(maxAttempts: 3), null, $clock, $logger, null, $ledger);
$total = $writeUnit->run(function (int $attempt, ?Throwable $previous) use ($orderId): Money {
    return $runner->run(fn () => $orders->get($orderId)->recalculate());   // reloads on every attempt
});
```

`WriteUnitInterface` has no Doctrine or Symfony type in its signature, so a DDD / hexagonal application service can
depend on it; `WriteUnit` is the Doctrine adapter behind it.

#### A bundle's own entity manager (1.7)

A replay repairs every entity manager by default, the host's default one included (since 1.8 without clearing one that
managed entities before the unit, see [Replays and the host's entities](#replays-and-the-hosts-entities-18)). A bundle whose unit writes
only through its own manager scopes the repair, so the host's entities stay managed (audit UD2-L-2):

```php
$unit = $writeUnit->forManagers('my_bundle');              // WriteUnit (the Doctrine adapter)
// Plain PHP: new WriteUnit($registry, $policy, ..., managers: ['my_bundle']);
$unit->run(fn (int $attempt) => $runner->run(fn () => $this->save($command)));
```

Only the named managers are reset or cleared between attempts; leftover transaction levels are still rolled back on
every connection. Name every manager the unit writes through (a manager outside the scope found closed, or pending
changes outside the scope when a replay is abandoned, make the repair cover every manager): a replay that would start inside a transaction or over pending changes on any
connection or manager is abandoned with `ConcurrencyConflict`. An empty list or an unknown name throws
`InvalidArgumentException`.

### Controllers: `#[AsWriteUnit]`

```php
use Nowo\TransactionDoctrine\WriteUnit\AsWriteUnit;

final class TaskController
{
    #[AsWriteUnit]
    #[Route('/tasks/{id}/move', methods: ['POST'])]
    public function move(Task $task, Request $request): Response { /* ... */ }
}
```

The listener runs after the security attribute listeners and the request payload resolvers
(kernel.controller_arguments, priority -10100). On a replay:

- only the **top-level Doctrine entity arguments** are reloaded, by identifier, from the cleared or reset manager (an
  entity that no longer exists answers 404). Entities inside an array or collection argument (a custom resolver) are
  not reloaded: they stay detached, and writing them into an association fails the replay (a 500, nothing written);
  an unsaved entity built by a resolver (no identifier) answers 404 on a replay. Every other argument keeps its first-attempt value: `#[MapRequestPayload]` /
  `#[MapQueryString]` DTOs, `#[MapUploadedFile]` files, the `Request`, values another listener set;
- a signed-in user that is an entity is reloaded into the token; when it no longer exists the replay **fails closed**
  (403) instead of running with the stale user;
- access checks (`#[IsGranted]` and the other attribute listeners) are **not repeated**: they ran once on the
  first-attempt entities, and the replay acts on the same rows reloaded, whose state may have changed meanwhile (the
  write that caused the conflict). Put checks that depend on that state inside the action.

For controllers you cannot annotate, list the route names. An entry matches the route name **exactly**; `*` is an
explicit wildcard (for tenant-prefixed copies of a route):

```yaml
nowo_transaction_doctrine:
    controller_routes:
        - app_invoice_pay                   # exact
        - '*_app_invoice_pay'               # org_app_invoice_pay, general_app_invoice_pay, …
```

List only actions you know commit at most once (or are idempotent). Listing **a bundle's route** also needs that
bundle's `ConflictResponseFormatterInterface`: the responder answers at priority 64 and stops the event, so without a
formatter the bundle's API clients get this package's JSON shape (`{"error": "concurrency_conflict"}`) instead of the
bundle's own when the unit gives up. ChatKit, Wiki and TimeTrack ship formatters in their next minor; until then do
not list their routes.

### Messenger middleware

```yaml
# config/packages/messenger.yaml
framework:
    messenger:
        buses:
            messenger.bus.default:
                middleware:
                    - nowo_transaction_doctrine.write_unit_middleware   # before doctrine_transaction
```

Every message a **worker consumes** (`ConsumedByWorkerStamp`) runs as one write unit: a lock conflict is replayed
in-process after a few milliseconds instead of waiting for the transport's retry delay. Messages handled synchronously
inside a web request are left to the request. A message whose other handler already succeeded, or whose failure came
from messages dispatched after the handler (`DelayedMessageHandlingException`), is not replayed in-process. After the
last attempt the `ConcurrencyConflict` goes out inside a `HandlerFailedException`, so retry strategies and the failure
transport see the usual shape.

### Replays and the host's entities (1.8)

Audits VD2-4 / VQ, REQ-RUNTIME-003 rule 2 (never clear or reset an open host entity manager). The unit starts only
when no manager holds pending work, so whatever is pending or changed after a failed attempt is the attempt's. For
each open manager that already managed entities before `run()`, after the rollback and before the next attempt:

1. host entities a flush of the attempt deleted are managed again (the rollback restored their rows);
2. the attempt's unflushed work is dropped: `remove()` of a host entity cancelled, a `remove()` of an entity the
   attempt loaded itself forgotten (that entity is detached), orphan removals cancelled (a `removeElement()` or
   `clear()` on an `orphanRemoval` collection schedules the delete at once), computed updates and collection work
   forgotten;
3. what the attempt brought in (loaded, referenced, persisted) is unlinked from the host's entities and detached,
   without cascading into them;
4. host entities are reloaded from the database through their entity persister (never `EntityManager::refresh()`,
   which cascades and stops at a detached entity): **every** initialised host entity when a flush wrote during the
   attempt (a flush moves Doctrine's original data to the rolled-back values, and bumps a `#[Version]`), otherwise the
   ones the attempt touched: changed (also behind a `computeChangeSets()` call inside the attempt, which moves the
   original data too), re-hydrated (`refresh()`, a proxy initialised), removed, or written by one of its flushes. A reload costs one query
   per entity and brings back fields, version, to-one associations and fresh (uninitialised) collections.

The same objects stay managed and the next attempt starts from their stored state. When a host entity cannot be
brought back (the attempt detached it, or it touched it and its row is gone or its reload threw: a failing `postLoad`
listener) the unit is **not** replayed. A host entity the attempt did not touch, whose row another session deleted
meanwhile, is left as the host held it and does not stop the replay. When the unit is not replayed: it ends with `ConcurrencyConflict` (409, `Retry-After`,
`CONFLICT_001`: nothing committed), after every other step ran, so the host's next flush writes nothing of the
attempt. The manager stays open and is never cleared. A closed manager (the ORM closes it after a failed flush) is
still reset through the registry, as before. A manager reset in place during the attempt (DoctrineBundle's lazy service: the same object, a new
entity manager behind it) counts as replaced, and a manager the attempt cleared entirely is not counted as unrestorable:
in both cases the replay goes ahead (1.8.1). Since 1.8.2 the host's earlier entities are re-attached to the manager
the registry now serves, there and after any attempt whose own flush failed (the ORM closes the manager and the
repairer resets it), or that detached every host entity: each initialised one whose identity no other object holds is
registered under its identifier from before the run and reloaded through its entity persister, so the same objects
stay managed and the replay's writes to them are flushed (audits VQ5-1 / VQ5-2). An uninitialised proxy the host holds
is registered again too: as it is when the manager kept its unit of work, reloaded through the new manager after a
reset (the same object; audit VQ6-1). The unit gives up with `ConcurrencyConflict` (409, `CONFLICT_001`) when a host
entity has no identifier or another object holds its identity, when one the attempt touched has lost its row, or when
a versioned host entity has another version in the database than when `run()` started (someone committed in between:
the host's own flush would refuse it, audit VQ6-2). An untouched host entity whose row another session deleted is
forgotten again and stays stale, as on the restore path.

What a re-attach (and any reload of a host entity) means for your objects (audit VQ6-6):

- `postLoad` listeners run for each reloaded entity;
- mapped fields, version and to-one associations come back from the database; do not rely on transient (unmapped)
  state across a replay: a proxy bound to the new manager starts from its class defaults, and anything derived from
  mapped state is stale;
- in-memory edits to read-only entities (`readOnly: true`), which no flush writes anyway, are reverted;
- to-many collections are replaced by fresh, uninitialised `PersistentCollection` objects: a collection object you
  held before is no longer the entity's; read it again from the entity.

### Request memos between attempts (1.4.0)

Between two attempts the unit clears every open entity manager (or resets a closed one; since 1.8 a manager that
managed entities before the unit is restored instead): every entity loaded by the
failed attempt is **detached**. A per-request (or per-message) memo that kept one of them hands the replay a detached
entity: writing it into an association fails the flush with `ORMInvalidArgumentException` (a 500 instead of the
conflict answer), and changes made to it are silently never written.

**Request memos that hold entities must implement `ResetBetweenAttemptsInterface`, or store ids.**

```php
use Nowo\TransactionDoctrine\WriteUnit\ResetBetweenAttemptsInterface;
use Symfony\Contracts\Service\ResetInterface;

final class OrganizationContext implements ResetBetweenAttemptsInterface, ResetInterface
{
    private ?Organization $organization = null;

    public function __construct(private readonly OrganizationRepository $organizations, private readonly RequestStack $requests)
    {
    }

    public function current(): Organization
    {
        return $this->organization ??= $this->organizations->get($this->requests->getMainRequest()?->attributes->get('org'));
    }

    public function resetBetweenAttempts(): void   // before a write-unit replay
    {
        $this->organization = null;
    }

    public function reset(): void                  // between requests (kernel.reset)
    {
        $this->organization = null;
    }
}
```

- With autoconfiguration the service is tagged `nowo_transaction_doctrine.reset_between_attempts` (constant
  `ResetBetweenAttemptsInterface::TAG`). Without it, tag the service yourself.
- **Order:** tag priority, higher first, then registration order: `#[AsTaggedItem(priority: 10)]` on the class, or a
  `priority` attribute on the tag. Reset a memo that others derive from after them (lower priority).
- **When:** after the failed attempt's managers were cleared or reset and after the pause, right before the next
  attempt; for every entry point (`#[AsWriteUnit]`, `controller_routes`, the Messenger middleware, the programmatic
  `WriteUnitInterface` service). **Never** before the first attempt, never after the last failure (no replay follows;
  emptying the memo between requests is your own `ResetInterface` / `kernel.reset`, which does **not** run in a
  FrankenPHP worker with kernel reset off, so a memo there must be request-scoped some other way), never when the unit runs once (inside a transaction, pending
  changes, an attempt that already committed).
- **Failure:** an exception thrown by a resetter abandons the replay. The unit gives up with `ConcurrencyConflict`
  (409 + `Retry-After`; for a message, a `HandlerFailedException` the transport retries): its previous exception is
  the attempt's lock conflict, and `ConcurrencyConflict::$resetFailure` holds the resetter's exception. An error is
  logged. Keep resetters to dropping references; reload lazily on the next read.
- **Leftovers:** a resetter (or retry listener) that leaves a transaction open or entity changes pending would make the
  replay run nested (its flush never commits) or write those changes. The unit discards them and gives up the same way,
  `$resetFailure` being a `LogicException`. Never open transactions, flush or persist in a resetter.
- A **Generator** passed as `$resetters` (plain PHP) is read once into a list; a Symfony tagged iterator is rewindable.
- Storing **identifiers** instead of entities needs no hook: the replay loads them again from the current manager.

The unit also dispatches a PSR-14 `WriteUnitRetryEvent` (on `event_dispatcher`, after the resetters, with the same
timing) for observers (metrics, tracing) or state you cannot tag. It carries `attempt` (the attempt about to run, 2 or
more), `failure`, `kind` and `unit`: the route name for controllers, the message class for consumed messages, or what
a programmatic caller passed as the second argument of `WriteUnit::run($work, 'invoice_pay')`. A listener that throws
abandons the replay like a failing resetter. Listeners should record only `kind`, `unit`, `attempt` and the exception
class (`$event->failure::class`), never `$event->failure->getMessage()`: DBAL messages can carry SQL and parameters.

```php
#[AsEventListener]
final class WriteUnitReplayMetrics
{
    public function __invoke(WriteUnitRetryEvent $event): void { /* count $event->unit, $event->kind */ }
}
```

Plain PHP: `new WriteUnit($registry, $policy, null, $clock, $logger, null, $ledger, [$memo], $dispatcher)`.

## Lock-conflict answer: 409 + Retry-After

When the final attempt still conflicts, the bundle's `ConcurrencyConflictResponder` (kernel.exception, priority 64,
before the bundles' own mappers) answers **409 Conflict** (configurable: `conflict_response.status: 503`) with
`Retry-After` (`conflict_response.retry_after`, 1 s) and `Cache-Control: no-store, private`:

- **JSON** (XHR, a JSON body, `Accept: application/json`, `_format: json`, or a path under `json_path_prefixes`,
  default `/api/`):

  ```json
  {"error": "concurrency_conflict", "code": "CONFLICT_001", "message": "Your change was not saved because the same data was being changed at the same time. Nothing was lost: try again."}
  ```

  When part of the unit was already committed: `{"error": "concurrency_conflict_partial", "code": "CONFLICT_002",
  "message": "Part of your change may have been saved…"}` and no `Retry-After` (see
  [Conflict codes](#conflict-codes-conflict_001-and-conflict_002-150)).

- **HTML:** a branded page "Someone else was saving at the same moment" with **Try again** (the page itself for a GET,
  the same-host page the form was sent from after a POST, else home). Template `@NowoTransactionDoctrine/conflict.html.twig`;
  when `nowo-tech/ui-kit-bundle` is installed it extends UiKit's error page (`@NowoUiKit/error/status.html.twig`).
  Override it in `templates/bundles/NowoTransactionDoctrineBundle/conflict.html.twig` or with
  `conflict_response.template`. Without Twig a plain, escaped page is built. The page carries the code on its
  `data-testid="concurrency-conflict"` element: `data-conflict-code="CONFLICT_001"` (or `CONFLICT_002`); the template
  receives it as `conflict_code`.

The responder logs one constant warning (`A write gave up after repeated database lock conflicts; answered the conflict
status.`) with the route name, method, attempts, status, `committed` and `code`; never the URL, SQL or a message.

### Exception-mapping and response hooks

The responder never matches route names. A failure is a conflict when:

1. it (or anything in its previous chain) implements `Nowo\TransactionContract\LockConflictExceptionInterface` (or its deprecated alias `Nowo\TransactionDoctrine\WriteUnit\LockConflictExceptionInterface`)
   (`ConcurrencyConflict` does); or
2. a service implementing `ConflictExceptionMapperInterface` says so (autoconfigured, tag
   `nowo_transaction_doctrine.conflict_exception_mapper`):

```php
use Nowo\TransactionDoctrine\Symfony\Conflict\ConflictExceptionMapperInterface;

final class BoardLockedMapper implements ConflictExceptionMapperInterface
{
    public function isConflict(Throwable $failure): bool
    {
        return $failure instanceof BoardLockedException;
    }
}
```

A bundle or host shapes the answer of **its own requests** with a `ConflictResponseFormatterInterface` (tag
`nowo_transaction_doctrine.conflict_response_formatter`, highest priority first; return `null` to fall through). It
recognises its requests by its own means (a request attribute its listener set), and the responder still sets the
policy's status, `Retry-After` and `Cache-Control`:

```php
use Nowo\TransactionDoctrine\Symfony\Conflict\ConflictResponseContext;
use Nowo\TransactionDoctrine\Symfony\Conflict\ConflictResponseFormatterInterface;

final class TaskApiConflictFormatter implements ConflictResponseFormatterInterface
{
    public function format(Request $request, ConflictResponseContext $context): ?Response
    {
        if (!$request->attributes->getBoolean('_task_api')) {
            return null;
        }

        return new JsonResponse(['err' => $context->message, 'ECODE' => $context->code->value]); // CONFLICT_001 | CONFLICT_002
    }
}
```

`map_transient_failures: true` registers a mapper that treats **any** transient storage failure reaching the kernel
as a conflict (not only write-unit conflicts), and a lost savepoint with no deadlock behind it as a `CONFLICT_002`
conflict (1.5.0). Unique violations and lost connections are never mapped. It runs before the bundles' own mappers, so it replaces their JSON
shapes: leave it off when you rely on them.

### Bundles that answer in their own shape

ChatKit, Wiki and TimeTrack map a transient storage failure on their own routes in their own JSON shape. They keep
their field names and read only the **status** from the shared `ConflictResponsePolicy` (service
`nowo_transaction_doctrine.conflict_response_policy`), so one setting drives the whole application:

```php
public function __construct(private ?ConflictResponsePolicy $conflictPolicy = null) {}

$policy = $this->conflictPolicy ?? new ConflictResponsePolicy();      // 409 + Retry-After 1 without the bundle
$response = new JsonResponse(['ok' => false, 'error' => 'unavailable'], $policy->status, $policy->headers($hint));
// HTML routes: throw $policy->httpException('The service is temporarily unavailable. Retry later.', $failure, $hint);
```

`headers($hint)` and `retryAfter($hint)` use a failure's own hint (`TransientStorageFailure::retryAfterSeconds()`)
when it has one, else `conflict_response.retry_after`.

To tell whether a failure is a conflict, call `TransientFailureClassifier::findConflict($failure)` (1.7) instead of
walking `getPrevious()`: it also looks inside Messenger wrappers (a deadlock in the second handler of a synchronous
`HandlerFailedException`, audits TA42-3 / UA2-5), with a bounded walk, and returns the conflict or null.
`findLockConflict()` finds only write-unit conflicts (`LockConflictExceptionInterface`), `findTransientFailure()` only
transient storage failures and lost savepoints. Unique violations and lost connections are never a conflict.

### Conflict codes: CONFLICT_001 and CONFLICT_002 (1.5.0)

Every conflict answer carries one code (nowo-tech REQ-RUNTIME-003 rule 6). It is a
`Nowo\TransactionContract\ConflictCode` (framework-free backed enum, transaction-contract >= 1.1; constants
`ConflictCode::RETRY_SAFE` and `ConflictCode::COMMITTED` for attributes and strings). The 1.5-1.9 enum
`Nowo\TransactionDoctrine\ConflictCode` is deprecated since 1.10 (same cases and values; see
[Framework-free conflict types](#framework-free-conflict-types-110)):

| Code | When | Client should | `Retry-After` | JSON `error` |
|------|------|---------------|---------------|--------------|
| `CONFLICT_001` | Nothing was committed (deadlock, lock wait timeout, serialization failure; the unit rolled back) | Retry | Yes | `concurrency_conflict` |
| `CONFLICT_002` | Part of the request may already be committed: `ConcurrencyConflict::$committed`, or a lost savepoint (1305 / 3B001) with no deadlock behind it | Read again; do not repeat blindly | No | `concurrency_conflict_partial` |

- JSON: the `code` key, next to the unchanged `error` key.
- HTML: `data-conflict-code` on the `data-testid="concurrency-conflict"` element.
- Formatters: `$context->contractCode` (1.10, the contract enum; `$context->code` is the deprecated enum).
- Own answers outside the responder (JSON-RPC, MCP tools, a console command): `ConflictCodeResolver::forFailure($failure)`;
  inside an HTTP request `ConflictCodeResolver::forRequest($request, $failure)` (1.10; before, the same static methods
  of the deprecated `ConflictCode`, which still work).

The status stays `conflict_response.status` (409 by default, 503 per host).

`CONFLICT_002` needs commit detection (`commit_detection`, on by default, or your own `CommitLedger` passed to the
write unit): without a ledger, an attempt that auto-committed part of its work (a flush outside a transaction) and then
met a conflict, for example on the version it just moved, is answered `CONFLICT_001` + `Retry-After` although part was
committed. Keep the ledger on to get `CONFLICT_002` there.

### Request commit watermark (1.6.0)

"Part committed" covers the **whole request** (REQ-RUNTIME-003 rule 6, request-level detection), not only the unit
that failed. A controller that commits one thing (a host listener, another bundle, an earlier write unit) and then
meets a conflict in a write unit that itself committed nothing must not answer `CONFLICT_001` + `Retry-After`: the
client's retry would repeat the first commit.

With `commit_detection` on (default), `RequestCommitWatermark` takes a `CommitMark` of the `CommitLedger` at
`kernel.request` (priority 4096, before routing, the firewall and the host's listeners) on the main request, in the
request attribute `CommitMark::REQUEST_ATTRIBUTE`. A sub-request (a fragment, a forward) carries the main request's
mark. The responder answers `CONFLICT_002` (no `Retry-After`) when the ledger moved since the mark.

A bundle that answers in its own shape gets the same rule with one call:

```php
use Nowo\TransactionDoctrine\ConflictCodeResolver;

$code = ConflictCodeResolver::forRequest($request, $failure);   // CONFLICT_002 when anything committed since the mark
```

Outside HTTP (a Messenger handler, a console command) take your own mark before the work, from the
`Nowo\TransactionDoctrine\WriteUnit\CommitLedger` service (`nowo_transaction_doctrine.commit_ledger`, present only with
`commit_detection`):

```php
$mark = new CommitMark($ledger);
// … the work …
$code = ConflictCodeResolver::forFailure($failure, $mark);
```

Without commit detection there is no mark and the failure alone decides, as in 1.5. A commit before the mark (an
earlier request of the same worker, a listener with a priority above 4096) does not count. The ledger is a monotonic
counter and the mark lives on the request, so nothing needs a reset in a FrankenPHP worker. The ledger sees only
connections wrapped by `CommitTrackingMiddleware` (every DBAL connection of the `doctrine` bundle): writes through
another channel (a PDO session handler, an HTTP call) are invisible to it. A Doctrine Messenger transport send is a
write on a tracked connection, so it counts: that is correct, the message is durable.

### The X-Conflict-Code header (1.6.0)

Every conflict answer of the responder carries `X-Conflict-Code: CONFLICT_001` or `X-Conflict-Code: CONFLICT_002`
(platform convention, REQ-RUNTIME-003 rule 6, audit TH X-2), whatever built the body (JSON, the branded page, a
formatter). The header holds **only these two values**: a domain conflict (for example a settings-changed 409) puts its
own code in the body, never in this header.

A bundle that answers itself, or that renders through the host's error page, sends it through the policy:

```php
$code = ConflictCodeResolver::forRequest($request, $failure);
$response = new JsonResponse(['error' => 'unavailable', 'code' => $code->value], $policy->status, $policy->headersFor($code, $hint));
// HTML routes rendered by the host's error page: the page carries the code in the header even when its body has none.
throw $policy->httpExceptionFor($code, 'The change could not be saved. Reload and try again.', $failure, $hint);
```

`headersFor()` returns `X-Conflict-Code` always and `Retry-After` only for `CONFLICT_001`. `headers()` and
`httpException()` keep their 1.5 output (`Retry-After` only) for BC; prefer the `…For()` variants. From 1.10
`headersFor()` and `httpExceptionFor()` take either `ConflictCode` enum.

- **Cross-origin APIs** must list the header in `Access-Control-Expose-Headers` (for example NelmioCorsBundle
  `expose_headers: ['X-Conflict-Code', 'Retry-After']`), or browsers hide it from scripts.
- **Clients key on the `code` body key or on `X-Conflict-Code`, never on `error`.** The `error` strings differ between
  bundles (`concurrency_conflict`, `unavailable`, `conflict`) and are kept only for BC.

### Framework-free conflict types (1.10)

transaction-doctrine is not framework-free (its resolver reads HttpFoundation requests and Messenger wrappers), so a
bundle whose `Domain` / `Contract` layer named its types failed REQ-ARCH-002 (Deptrac). Since 1.10 the four value
types live in [`nowo-tech/transaction-contract`](https://github.com/nowo-tech/transaction-contract) 1.1, with the
same names, values and semantics, and the old names are deprecated:

| Deprecated (removed in 2.0) | Use instead | How BC is kept in 1.x |
|---|---|---|
| `Nowo\TransactionDoctrine\TransientFailureKind` | `Nowo\TransactionContract\TransientFailureKind` | Class alias: the same enum |
| `Nowo\TransactionDoctrine\WriteUnit\ConcurrencyConflict` | `Nowo\TransactionContract\ConcurrencyConflict` | Class alias: the same class |
| `Nowo\TransactionDoctrine\WriteUnit\LockConflictExceptionInterface` | `Nowo\TransactionContract\LockConflictExceptionInterface` | Class alias: the same interface |
| `Nowo\TransactionDoctrine\ConflictCode` (the value) | `Nowo\TransactionContract\ConflictCode` | Own enum, same cases and values; `toContract()` / `fromContract()` |
| `ConflictCode::forFailure()` / `ConflictCode::forRequest()` | `Nowo\TransactionDoctrine\ConflictCodeResolver::forFailure()` / `forRequest()` | The old methods delegate and return the deprecated enum |

- **Aliases, not subclasses.** Each aliased old name *is* the contract type, so `catch`, `instanceof`, type
  declarations and `===` on enum cases match either name, in both directions: a `catch (WriteUnit\ConcurrencyConflict
  $e)` catches a `new Nowo\TransactionContract\ConcurrencyConflict(…)`, and a contract `catch` catches one built under
  the old name. The aliases are registered eagerly (Composer `autoload.files`, `aliases.php`), because `catch` and
  `instanceof` never trigger the autoloader.
- **ConflictCode is the exception**: it keeps its static `forFailure()` / `forRequest()`, so it stays an enum of its
  own. `ConflictCode::Committed !== Nowo\TransactionContract\ConflictCode::Committed`; convert with
  `$code->toContract()` / `ConflictCode::fromContract($code)`, or compare `->value`. Every transaction-doctrine API that
  takes a code (`ConflictResponsePolicy::headersFor()` / `httpExceptionFor()`, `ConflictResponseContext`) accepts both.
- Internally transaction-doctrine now uses the contract names; write units still throw the same
  `ConcurrencyConflict` class.

**Migrating a bundle** (one line): `use Nowo\TransactionContract\{ConflictCode, TransientFailureKind,
ConcurrencyConflict, LockConflictExceptionInterface};` instead of the `Nowo\TransactionDoctrine\…` names, and
`ConflictCodeResolver::forRequest()` / `forFailure()` instead of `ConflictCode::forRequest()` / `forFailure()` at the
HTTP / Messenger edge. Require `nowo-tech/transaction-contract: ^1.1` directly when the `Domain` / `Contract` layer
names these types, together with `nowo-tech/transaction-doctrine: ^1.10`, and compare codes with `->retrySafe()` or
`->value`, never `===` across the two enums.

## How bundles comply with REQ-RUNTIME-003 using transaction-doctrine

A bundle that writes inherits most of REQ-RUNTIME-003 from this package:

1. **One transaction per write unit (rule 1):** run each user action through `TransactionRunnerInterface`
   (`DoctrineTransactionRunner`, or the bundle's adapter); mark controllers `#[AsWriteUnit]` or list them in
   `controller_routes`; consume Messenger messages through `WriteUnitMiddleware`.
2. **Nested transactions repair themselves (rule 3):** the runner and `ConnectionRepairer` bring the nesting level back
   to where it started; a lone lost savepoint is never success.
3. **409 + code (rule 6):** let `ConcurrencyConflict` reach the kernel; the responder answers 409 + `CONFLICT_001`
   + `Retry-After`, or `CONFLICT_002` without it when the unit already committed (`commit_detection`, on by default).
   A bundle with its own error shape registers a `ConflictResponseFormatterInterface` and copies `$context->code`; a
   bundle that maps a transient failure itself reads the status and headers from `ConflictResponsePolicy`
   (`headersFor($code)`, `httpExceptionFor($code, …)`: `X-Conflict-Code` + `Retry-After` only for `CONFLICT_001`) and
   the code from `ConflictCodeResolver::forRequest($request, $failure)` (1.10; counts commits earlier in the request).
   Name the conflict types from `Nowo\TransactionContract` in the bundle's domain / contract layer (1.10).
   Never map unique violations or lost connections to a conflict.
4. **Never reset or clear the host's entity manager (rule 2):** build the runner with `forHostEntityManager()` when
   it receives the host's manager; `forEntityManager()` is for the bundle's own.
5. **Safe replays (rule 7):** request memos implement `ResetBetweenAttemptsInterface` (or store ids); side effects
   run after the commit.
6. **Prove it:** a real-database CI job (MySQL 8.4, MariaDB 11.x, PostgreSQL 16+, DBAL 3 and 4) with two-connection
   race tests asserting the status, the code, `Retry-After`, the stored data and a usable connection; document the
   write paths in the bundle's `docs/CONCURRENCY.md`.

What remains the bundle's own job: choosing the concurrency control of each write (rule 4: version column,
`FOR UPDATE`, atomic counters, unique key plus catch), exact business keys (rule 5) and idempotency keys (rule 7).
See [CONCURRENCY](CONCURRENCY.md) for this package's own write paths.

## Worker connection hygiene

With `worker_hygiene: true` (default) a closed `EntityManager` never survives into another request or message, and
a connection that failed is checked before the next unit (FrankenPHP worker mode with kernel reset off):

| Event | Priority | Action |
|-------|----------|--------|
| `kernel.request` (main) | 4096 | Reset closed entity managers (no query). With `commit_detection`, `RequestCommitWatermark` also takes the request's commit mark at this priority (1.6.0) |
| `kernel.exception` | 4096 | A DBAL, driver, PDO or ORM failure marks the request (never answers) |
| `kernel.terminate` | -4096 | After the response of a marked request: reset closed managers, roll back leftover levels, ping each **connected** connection (closed when it no longer answers; DBAL reconnects on the next query) |
| `WorkerMessageFailedEvent` | -4096 | The same repair after a consumed message failed with a database error |

The only SQL it runs is that ping (the platform's dummy select), and only after a database failure. Every service of
the bundle is stateless: the failure mark lives on the request, the wrapped controller on the event, and nothing of
a request, user or tenant is kept on a service.

## Outermost-commit epoch per connection (1.9)

`CommitLedger::count()` tells that *something* committed since a mark, anywhere in the process. Code that defers work
until "its" transaction commits (an outbox released at `kernel.terminate`, a cache mark held until commit) needs more:
whether **that very transaction** committed. With commit tracking on (the bundle's `commit_detection`, or
`Dbal\CommitTrackingMiddleware` fed by your ledger), mark the outermost transaction right after the write and read its
outcome later:

```php
$mark = $ledger->mark($connection);   // inside the transaction that holds your write
// … later, at the boundary …
match ($ledger->outcome($mark)) {
    true  => $this->release(),         // committed (or the write was auto-committed: marked outside a transaction)
    false => $this->drop(),            // rolled back, refused at commit, or lost with its connection before COMMIT
    null  => $ledger->ended($mark)
        ? $this->reconcile()           // the connection was lost during COMMIT: the server may have committed
        : $this->keepWaiting(),        // still open
};
```

Each driver-level BEGIN opens a new transaction of that connection; its COMMIT, ROLLBACK, a refused COMMIT, or the
connection going away with it open (closed, lost: the server rolls it back) records how it ended. Savepoints are plain
SQL inside it and never count, so a bundle that released its savepoint inside a host transaction the host then rolled
back reads `false`, however many unrelated writes commit afterwards (the "phantom" case of an audit-trail outbox).
Marking inside a transaction the ledger did not see throws `LogicException`.

How each server ends a transaction is followed:

| Case | Outcome |
|---|---|
| PostgreSQL: a statement failed inside the transaction (a caught unique violation), then COMMIT | `false`: the server answered the COMMIT with a ROLLBACK, which PDO reports as a success. A rollback to a savepoint taken before the failure (DBAL's nested `rollBack()`) ends that state |
| MySQL / MariaDB: a deadlock inside the transaction | `false` at once: the server rolled the whole transaction back; what follows auto-commits (a mark taken now, while DBAL still counts the transaction open, is an auto-commit mark) |
| MySQL / MariaDB: a statement that commits implicitly (DDL, `TRUNCATE`, `LOCK TABLES`, `SET autocommit = 1`…) | `true` at once: the server committed it; what follows auto-commits (likewise) |
| The connection is lost **during** COMMIT (`ConnectionLost`, SQLSTATE 08xxx, MySQL 2006 / 2013 / 4031) | `null` with `ended()` true: unknown, the server may have committed |
| DBAL's `close()` with the transaction open | `false` once the driver connection is released (a prepared statement still referenced keeps it until it is freed) |

Each mark holds its transaction's outcome itself: it is never forgotten, however many transactions follow, and goes
away with the last mark. The ledger keeps only the open transaction per native connection, weakly: no reset is needed
in worker mode. The outcome of a driver without a native connection object stays unknown.

## Host-flush probe (1.9)

REQ-ARCH-001 rule 6 moves the bundles' writes to a private entity manager in their 2.0. A host that relied on a bundle
write flushing **its own** pending changes would silently lose them after the flip. A bundle that still flushes the
host's manager (host mode) calls the probe right before that flush:

```php
public function __construct(private HostFlushProbe $probe /* nowo_transaction_doctrine.host_flush_probe */) {}

$this->probe->beforeHostFlush($entityManager, 'NowoWikiBundle', ['Nowo\\WikiBundle\\Entity']);
$entityManager->flush();
```

Every entity class outside the bundle's namespaces with pending work in the host's unit of work triggers one
`E_USER_DEPRECATED` per bundle and class per unit of work: *"Your pending changes to App\\X were flushed by
NowoWikiBundle; 2.0 no longer does."* The host's deprecation log becomes the exact migration inventory. The method
returns those classes. Pending work is:

- a scheduled insert or delete, and an entity orphan removal will delete;
- a managed entity whose fields, to-one associations or collections differ from what was loaded (an object field
  replaced by an equal one counts only where the installed ORM writes it), and the new entities a changed association
  would cascade-persist;
- the owner of a collection `clear()` scheduled for deletion (a many-to-many's join rows);
- each entity's own class decides: a host subclass of a bundle-owned single-table root is reported, a bundle subclass
  of a host root is not.

Never reported: read-only entities (`readOnly: true`, or loaded read-only), and `DEFERRED_EXPLICIT` entities the host
did not `persist()` again; Doctrine writes neither. Not seen: changes inside an object field modified in place (Doctrine
does not write them either), and work a listener adds during the flush itself.

It is read-only and cheap: no change-set computation, nothing flushed, cleared, closed or reset (REQ-RUNTIME-003);
classes of the identity map inside the bundle's namespaces are skipped without looking at an entity. The Symfony
bundle registers one shared instance (autowirable `HostFlushProbe`) and resets it at every unit-of-work boundary
(`unit_of_work_boundaries`, on by default: main request, Messenger message, outermost console command; worker mode
with kernel reset off included) and at `kernel.reset`. Without the bundle, create one per unit of work.

Since 1.9.1 only the boundaries of a unit of work that runs inside no other one reset it (and the private managers):

- a console command: when no other command, no message and no main request runs (a command run in-process by a
  command, a handler or a controller keeps the outer unit's state);
- a Messenger message: when no other message is in flight (`messenger:consume` resets at every message; a worker run
  in-process by a handler keeps the outer message's state);
- a main request: when no other main request and no message is in flight, whatever command runs. A long-running
  server command resets at every request; a main request handled inside another one or inside a message handler keeps
  the outer unit's state. Sub-requests are never boundaries. A regular command that makes a one-off in-process
  `HttpKernel::handle()` call resets at that request's start and end too, the same as messages inside
  `messenger:consume`: the entities the command loaded through a private manager become detached, and changes still
  pending in that manager are logged as a warning before the reset drops them.

A listener that throws at a boundary (`console.error`, `kernel.exception`, `WorkerMessageReceivedEvent`), an aborted
worker run or a message skipped with `shouldHandle(false)` never leaves the process "inside" a unit (the next unit
resets again).

Backed-enum fields (also arrays of enums on array / simple_array columns) are compared by their backing values, as
Doctrine's change-set computation does: a loaded, untouched entity with an enum column is not reported (1.9.1).

The probe never breaks the bundle's write (1.9.1): a failure while inspecting the unit of work (a broken proxy, an entity
whose state cannot be read), or a host error handler that ignores `@` and throws on the deprecation, is caught and
logged as a warning when a PSR logger is wired (`new HostFlushProbe($logger)`; the Symfony bundle passes the `logger`
service, channel `transaction_doctrine`), otherwise swallowed. The warning's context holds `bundle`, `class` (the entity
class, for a failed deprecation) and `exception_type` (the failure's class), never the failure's message or trace. A
failed inspection reports and returns no classes.

## Private entity manager kit (1.9)

The shared shape of the private managers TaskBoard, Wiki, ChatKit and Vault ship (REQ-ARCH-001 rule 6, zero-config):
a bundle's repositories and services write through a manager of their own on the application's connection, so a
bundle flush never commits an application change and a failed bundle write closes only that manager.

| Piece | Role |
|---|---|
| `PrivateManager\PrivateEntityManager` | Stable decorator over a private `EntityManager` created on the source manager's connection, configuration (own repository factory) and event manager; SQL filters mirrored on every call; replaced when closed, on another connection, or stale after a rollback; dropped by `reset()` (pending changes logged per class) |
| `PrivateManager\PrivateManagerRegistry` | The `ManagerRegistry` the bundle's services get: the bundle's manager name and entity namespaces resolve to the private manager, everything else to the application's registry |
| `PrivateManager\PrivateEntityManagerMiddleware` (+ driver, connection) | DBAL middleware (DBAL 3 and 4) telling the private manager how the connection's transactions end, so a rollback of a level it wrote or loaded in makes it stale |
| `PrivateManager\DependencyInjection\PrivateEntityManagerPass` | Checks the source manager exists and tags the middleware `doctrine.middleware` for its connection |
| `PrivateManager\PrivateManagerRepositoryFactory` | One factory per private manager (no per-instance repository leak in worker mode); DoctrineBundle service repositories still come from the source factory |

Wiring in a bundle (Symfony):

```php
$services->set('my_bundle.private_entity_manager', PrivateEntityManager::class)
    ->args([service('doctrine'), param('my_bundle.entity_manager'), MyEntity::class, 'NowoMyBundle', service('logger')->nullOnInvalid()])
    ->tag(PrivateEntityManager::TAG);   // reset at every unit-of-work boundary by transaction-doctrine's bundle
$services->set('my_bundle.registry', PrivateManagerRegistry::class)
    ->args([service('doctrine'), service('my_bundle.private_entity_manager'), ['Nowo\\MyBundle\\Entity'], param('my_bundle.entity_manager')]);
$services->set('my_bundle.private_entity_manager_middleware', PrivateEntityManagerMiddleware::class)
    ->args([service('my_bundle.private_entity_manager'), 'nowo_my_bundle_']);
// In the bundle's build(): $container->addCompilerPass(new PrivateEntityManagerPass('my_bundle.private_entity_manager_middleware', 'my_bundle.entity_manager', 'my_bundle.doctrine.entity_manager'));
```

The tables do not move and the connection is shared: a transaction the application opened around a bundle call
includes the bundle's rows (its flushes then use savepoints). A rollback of a level the private manager did not write
in, or of one of the bundle's own savepoints (the middleware's prefix), leaves it alone; one of a savepoint the
application named itself counts as undoing everything pending. A stale manager with pending work (a managed orphan
removal included, since 1.9.2) is kept until that work is flushed or the boundary. A connection closed or lost with
its transaction open (`ConnectionRepairer`, `DoctrineTransactionRunner`, `WorkerConnectionHygiene`), a rollback to a
savepoint that fails (MySQL / MariaDB after a deadlock), and a PostgreSQL COMMIT after a statement failed in the
transaction (the server answers it with a ROLLBACK), make it stale too: no ghost entity of a rolled-back write, no
silent 0-row `UPDATE`. The application's managers are never flushed, cleared, closed or reset by the kit.

Things to know when moving a bundle onto the kit:

- `PrivateManagerRegistry::getManager()` (no name, or the bundle's manager name) returns the **private** manager, also
  when the bundle then works with an application entity: persisting an application entity through it inserts it
  again (a duplicate key), and changes to application entities loaded through it are flushed by the bundle. Use
  `getManagerForClass()`, which routes application classes to the application's manager, or keep application entities
  out of the bundle's flushes.
- A bundle entity that references an application entity needs a reference from the private manager
  (`$private->getReference(App\User::class, $id)`), not the instance the application's manager holds: that one is
  unknown to the private manager, which would try to insert it.
- Service repositories (`ServiceEntityRepository`) take a `ManagerRegistry`: give them the `PrivateManagerRegistry`,
  or they write through the application's manager.
- DBAL 3 with `use_savepoints` off: a nested `rollBack()` runs no SQL, so DBAL marks the application's transaction
  rollback-only; a failed private flush inside an application transaction then makes the application's commit fail.
  Turn savepoints on (always on in DBAL 4).
