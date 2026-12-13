---
breadcrumb:
  - Components
  - Connection
summary-order: ;4
keywords:
  - connection
  - pdo
  - database
  - transaction
  - read-write
  - logging
---

# ⚡️ Connection

> ℹ️ **Note**: While the Connection component is part of the **Hector ORM** ecosystem, it is available as a standalone
> package: [`hectororm/connection`](https://github.com/hectororm/connection).
> You can find it on [Packagist](https://packagist.org/packages/hectororm/connection).
> You can use it independently of the ORM, in any PHP application. 🎉

The `hectororm/connection` package provides a lightweight and highly flexible abstraction layer for managing PDO-based
database connections in PHP. It enables clean handling of basic SQL execution, read/write DSN separation, transactions,
and driver introspection, making it suitable for both simple scripts and advanced web applications.

This guide covers how to create and configure connections, run queries, manage transactions, use multiple connections,
introspect driver capabilities, and enable query logging for development and debugging purposes. 🧰

## Creating a connection

The `Connection` class allows you to establish a connection using a DSN (Data Source Name). You can optionally provide
credentials, define a connection name, set up a read-only replica, or inject a logger instance.

### Constructor parameters

| Parameter        | Type           | Default         | Description                                          |
|------------------|----------------|-----------------|------------------------------------------------------|
| `dsn`            | `string`       | —               | DSN string for write operations (required)           |
| `username`       | `string`       | `null`          | Optional database username                           |
| `password`       | `string`       | `null`          | Optional database password                           |
| `readDsn`        | `string`       | `null`          | Optional DSN string for read operations              |
| `name`           | `string`       | `'default'`     | Optional connection name                             |
| `logger`         | `Logger`       | `null`          | Optional logger instance to capture executed queries |
| `options`        | `array`        | `[]`            | Driver-specific PDO options (since 1.5)              |
| `dateTimeFormat` | `string`       | `'Y-m-d H:i:s'` | Format of the bound date/time values (since 1.7)     |
| `timezone`       | `DateTimeZone` | `null`          | Storage timezone of the database (since 1.7)         |

`dateTimeFormat` and `timezone` are described in [Date/time parameters](#datetime-parameters).

### Simple connection

```php
use Hector\Connection\Connection;

$connection = new Connection(
    dsn: 'mysql:host=localhost;dbname=mydb',
    username: 'root',
    password: 'secret'
);
```

### Using secrets in container environments

```php
$dsn = 'mysql:host=db;dbname=app';
$username = trim(file_get_contents('/run/secrets/db_user'));
$password = trim(file_get_contents('/run/secrets/db_pass'));

$connection = new Connection(
    dsn: $dsn,
    username: $username,
    password: $password
);
```

### Read/write separation

```php
$connection = new Connection(
    dsn: 'mysql:host=master.db;dbname=mydb;user=write_user;password=secret',
    readDsn: 'mysql:host=replica.db;dbname=mydb;user=read_user;password=secret'
);
```

Read operations will use the read DSN until a write or transaction begins, after which the write DSN is used
exclusively.

### PDO options

> 🆕 **Info**: *Since version 1.5*

`options` is passed as the `$options` argument of the PDO constructor. The same options apply to the read/write and
read-only connections, and are preserved when the connection is serialized.

```php
$connection = new Connection(
    dsn: 'mysql:host=localhost;dbname=mydb',
    username: 'root',
    password: 'secret',
    options: [
        PDO::ATTR_TIMEOUT => 5,
        // Driver-specific attributes are accepted as well (e.g. SSL options of pdo_mysql)
    ],
);
```

> ⚠️ **Warning**: Options such as `PDO::ATTR_AUTOCOMMIT` or `PDO::ATTR_ERRMODE` may interfere with the internal
> transaction handling and should not be altered lightly.

---

## Executing queries

The `Connection` class provides simple and expressive methods for executing SQL queries and retrieving data.

### Query methods

| Method                                                          | Description                                     |
|-----------------------------------------------------------------|-------------------------------------------------|
| `execute(string $sql, array $params = [])`                      | Execute a write query (e.g. `INSERT`, `UPDATE`) |
| `fetchOne(string $sql, array $params = [])`                     | Fetch a single row (or `null` if none found)    |
| `fetchAll(string $sql, array $params = [])`                     | Return a generator of all result rows           |
| `fetchColumn(string $sql, array $params = [], int $column = 0)` | Generator over a single column from result set  |
| `yieldAll(string $sql, array $params = [])`                     | Alias of `fetchAll(...)` using a generator      |
| `yieldColumn(string $sql, array $params = [], int $column = 0)` | Alias of `fetchColumn(...)` using a generator   |

### Usage example

```php
$affected = $connection->execute(
    'UPDATE users SET name = ? WHERE id = ?',
    ['Alice', 1]
);

$user = $connection->fetchOne('SELECT * FROM users WHERE id = ?', [1]);

foreach ($connection->fetchAll('SELECT * FROM users') as $row) {
    // Process each row
}

foreach ($connection->fetchColumn('SELECT email FROM users') as $email) {
    // Process each email address
}
```

### Date/time parameters

> 🆕 **Info**: *Since version 1.7*

`DateTimeInterface` objects can be passed as parameters. When the query is executed, the connection converts them to
the **storage timezone** of the database, then formats them:

```php
$connection = new Connection(
    dsn: 'mysql:host=localhost;dbname=mydb',
    timezone: new DateTimeZone('UTC'),
);

$connection->execute(
    'INSERT INTO events (starts_at) VALUES (?)',
    [new DateTimeImmutable('2026-01-02 03:04:05+09:00')]
);
// Binds '2026-01-01 18:04:05'

$events = $connection->fetchAll(
    'SELECT * FROM events WHERE starts_at < :date',
    ['date' => new DateTimeImmutable()]
);
```

| Parameter        | Default         | Description                                                             |
|------------------|-----------------|-------------------------------------------------------------------------|
| `dateTimeFormat` | `'Y-m-d H:i:s'` | Format of the bound value, e.g. `'Y-m-d H:i:s.u'` for `DATETIME(6)`     |
| `timezone`       | `null`          | Storage and [session timezone](#session-timezone); `null` uses PHP's default for bindings only |

Both values are available on `Connection::fromPdo()` too, can be read with `getDateTimeFormat()` and `getTimezone()`,
and are preserved when the connection is serialized.

The same conversion applies to every value bound through the connection, including the values given to the
[Query builder](query.md) and to the conditions of the [ORM builder](../orm/builder.md). Strings are bound as is.

When `timezone` is set, the ORM also uses it to store and read date/time values on this connection, except for
`DATE` columns. The timezone of [`DateTimeType`](data-types.md#storage-and-object-timezones) can differ: it
determines the timezone of the objects returned to your application.

> ⚠️ **Warning**: Date objects implementing `Stringable` (e.g. Carbon, Chronos) were bound through `__toString()`
> before 1.7, in their own timezone. They are now converted like any other `DateTimeInterface`: the bound value changes
> if the object is not in the storage timezone, or if its string format is not the connection format.

#### Limitations

- **One format per connection**: the format does not depend on the column. Format the value yourself for `DATE` or
  `TIME` columns on engines that compare dates as text (SQLite).
- **Microseconds**: the default format drops them.

### Session timezone

Since **1.7**, setting `timezone` also sets the database session timezone. This keeps server-generated values
such as `CURRENT_TIMESTAMP` and MySQL/MariaDB `TIMESTAMP` conversions aligned with bound dates.
With `timezone: null` (the default), Hector leaves the session untouched.

```php
$connection = new Connection('mysql:host=localhost;dbname=mydb', timezone: new DateTimeZone('UTC'));
$connection->execute(
    'INSERT INTO events (created_at, starts_at) VALUES (NOW(), ?)',
    [new DateTimeImmutable()]
); // Both values are in UTC.
```

Hector initializes both the writer and the reader when each PDO connection opens, including PDOs passed to
`Connection::fromPdo()`.

| Driver | Session initialization |
|--------|------------------------|
| MySQL, MariaDB, Vitess | `SET time_zone = ...` |
| PostgreSQL | `SET TIME ZONE ...` (an `INTERVAL` for fixed offsets) |
| SQLite and other drivers | No statement |

On MySQL and MariaDB, `UTC` is sent as `+00:00` and works without timezone tables. Named zones such as
`Europe/Paris` follow daylight saving time but require the server's timezone tables. Fixed offsets such as
`+02:00` do not follow daylight saving time. If the server refuses the timezone, Hector throws a `ConnectionException`.

### Last insert ID

```php
$connection->execute('INSERT INTO posts (title) VALUES (?)', ['Hello']);
$id = $connection->getLastInsertId();
```

---

## Transactions

Ensure atomic operations using transactions.

### Transactional callback

> 🆕 **Info**: *Since version 1.6*

`transaction()` runs a callback inside a transaction and returns its result. The callback receives the connection.
On success, the transaction is committed. On any exception, it is rolled back and the original exception is rethrown.

```php
$userId = $connection->transaction(function (Connection $connection): string {
    $connection->execute('INSERT INTO users (name) VALUES (?)', ['Bob']);
    $userId = $connection->getLastInsertId();
    $connection->execute('INSERT INTO profiles (user_id) VALUES (?)', [$userId]);

    return $userId;
});
```

#### Nested transactions

When a transaction is already active, `transaction()` uses a savepoint. A failing nested callback only discards its
own work: the outer transaction stays active and can still be committed.

```php
$connection->transaction(function (Connection $connection): void {
    $connection->execute('INSERT INTO orders (ref) VALUES (?)', ['A-1']);

    try {
        $connection->transaction(function (Connection $connection): void {
            $connection->execute('INSERT INTO order_notes (ref) VALUES (?)', ['A-1']);
            throw new RuntimeException('Optional step failed');
        });
    } catch (RuntimeException) {
        // Only the note is rolled back
    }
});
// The order is committed
```

This also applies to a transaction opened with `beginTransaction()` or directly on the PDO object.

> ⚠️ **Warning**: DDL statements (`CREATE`, `ALTER`, `DROP`, ...) trigger an implicit `COMMIT` on MySQL/MariaDB, which
> also discards savepoints. Work done before the DDL statement is committed and cannot be rolled back.

#### <span id="retrying-on-concurrency-failures">Retrying on concurrency failures</span>

The `attempts` parameter retries the whole transaction when it fails with a transient concurrency error: deadlock,
lock wait timeout, serialization failure or busy/locked SQLite database. Other exceptions are rethrown immediately,
and the last exception is rethrown when all attempts fail.

```php
$connection->transaction(function (Connection $connection): void {
    $connection->execute('UPDATE accounts SET balance = balance - 100 WHERE id = ?', [1]);
    $connection->execute('UPDATE accounts SET balance = balance + 100 WHERE id = ?', [2]);
}, attempts: 3);
```

Retries happen without delay. Nested transactions are never retried: these failures usually abort the outer
transaction, which is the one to retry.

> ⚠️ **Warning**: The callback is executed again on each attempt. Keep side effects outside the database (emails, HTTP
> calls, files...) out of the callback, make them idempotent, or defer them with
> [after-commit callbacks](#after-commit-callbacks).

To build your own retry policy (delay, logging...), use `DriverInfo::isRetryable()`, which detects these errors for the
current driver, including when the PDO exception is wrapped by another exception:

```php
try {
    $connection->transaction($work);
} catch (\Throwable $exception) {
    if (false === $connection->getDriverInfo()->isRetryable($exception)) {
        throw $exception;
    }
    // Schedule a new attempt
}
```

| Driver          | Retryable errors                                                     |
|-----------------|----------------------------------------------------------------------|
| MySQL / MariaDB | Deadlock (`1213`), lock wait timeout (`1205`), SQLSTATE `40001`      |
| PostgreSQL      | Serialization failure (`40001`), deadlock (`40P01`)                  |
| SQLite          | `SQLITE_BUSY` (`5`), `SQLITE_LOCKED` (`6`), including extended codes |
| Others          | SQLSTATE `40001`                                                     |

### <span id="after-commit-callbacks">After-commit callbacks</span>

> 🆕 **Info**: *Since version 1.6*

`afterCommit()` defers a callback until the data is actually committed. Use it for side effects outside the database
(notifications, messages, cache invalidation...), including from reusable code that may run inside nested
transactions.

```php
$connection->transaction(function (Connection $connection) use ($mailer, $order): void {
    $connection->execute('UPDATE orders SET status = ? WHERE id = ?', ['paid', $order->id]);

    $connection->afterCommit(fn() => $mailer->sendReceipt($order));
});
// The receipt is sent here, once the transaction is committed
```

Callbacks run in registration order, once the outermost transaction managed by Hector is committed:

| Situation                                          | Callbacks                                                    |
|----------------------------------------------------|--------------------------------------------------------------|
| Outermost transaction committed                    | Executed, in registration order                              |
| Nested transaction committed (savepoint released)  | Kept, and executed with the parent transaction               |
| Nested transaction rolled back                     | Discarded for this level; parent levels keep their callbacks |
| Outermost transaction rolled back or commit failed | Discarded                                                    |
| Failed attempt before a retry                      | Discarded; only the successful attempt's callbacks run       |
| No active transaction                              | Executed immediately                                         |

```php
$connection->transaction(function (Connection $connection): void {
    $connection->afterCommit(fn() => print "order\n");

    try {
        $connection->transaction(function (Connection $connection): void {
            $connection->afterCommit(fn() => print "note\n");
            throw new RuntimeException('Optional step failed');
        });
    } catch (RuntimeException) {
        // The "note" callback is discarded with its savepoint
    }
});
// Prints "order" only
```

The same rules apply to manual transactions: `commit()` runs the callbacks when it commits the outermost transaction.

#### Callback failures

Callbacks run after the commit: the data is **already committed** when a callback fails.

- The exception is rethrown unchanged by `transaction()` or `commit()`, and the remaining callbacks are discarded.
- The transaction is neither rolled back nor retried, even with `attempts` and a retryable exception.
- The pending callbacks are removed before they run: a failure never leaves them queued for a later commit.

Catch exceptions inside the callback when a failure must not reach the caller:

```php
$connection->afterCommit(function () use ($cache, $logger): void {
    try {
        $cache->invalidate('orders');
    } catch (\Throwable $exception) {
        $logger->error('Cache invalidation failed', ['exception' => $exception]);
    }
});
```

#### Limitations

- **Not durable**: callbacks live in memory. They are lost if the process stops between the commit and their
  execution. Use a transactional outbox when delivery must be guaranteed.
- **External transactions**: Hector cannot observe the commit of a transaction opened directly on the PDO object.
  `afterCommit()` throws a `LogicException` in that case, even inside Hector's nested levels.
- **Implicit commits**: when a DDL statement implicitly commits the transaction (MySQL/MariaDB), the pending callbacks
  are discarded, not executed.
- **One connection**: callbacks are tied to the connection on which they are registered. `ConnectionSet` and `Orm` do
  not provide `afterCommit()`: commits across several connections are not atomic.

### Manual transactions

```php
$connection->beginTransaction();
try {
    $connection->execute('INSERT INTO users (name) VALUES (?)', ['Bob']);
    $connection->execute('INSERT INTO profiles (user_id) VALUES (?)', [$connection->getLastInsertId()]);
    $connection->commit();
} catch (\Throwable $e) {
    $connection->rollBack(allTransactions: false);
    throw $e;
}
```

Since 1.6, nested `beginTransaction()` calls create savepoints, and `commit()` releases the current savepoint.
Only the outermost Hector-owned transaction is actually committed. `transaction()` uses these same methods.

Choose the rollback scope explicitly:

```php
$connection->rollBack(allTransactions: false); // Roll back only the current level
$connection->rollBack(allTransactions: true);  // Roll back all Hector-managed levels
```

With only one Hector-managed level, both options have the same effect. If the transaction was opened directly on PDO,
`beginTransaction()` creates a savepoint even at the first Hector level: committing or rolling back Hector's levels
preserves the caller's PDO transaction.

After an implicit DDL commit, `commit()` and `rollBack()` clear the obsolete nesting state without issuing transaction
commands; the next `beginTransaction()` opens a real transaction.

> **Migration to 2.0:** `$allTransactions = null` (the default) means `true` in 1.x and will mean `false` in 2.0.
> Omitting it while several Hector transaction levels are active emits `E_USER_DEPRECATED` since 1.6.
> Pass `allTransactions: true` to preserve full rollback, or `false` to isolate the current level.
> `transaction()` already passes `false` explicitly.

### Transaction API

| Method                                           | Description                                               |
|--------------------------------------------------|-----------------------------------------------------------|
| `transaction(callable $work, int $attempts = 1)` | Run the callback in a transaction (savepoint when nested) |
| `afterCommit(callable $callback)`                | Run the callback after the outermost commit               |
| `beginTransaction()`                             | Start a new transaction                                   |
| `commit()`                                       | Commit the current transaction                            |
| `rollBack(?bool $allTransactions = null)`          | Roll back all levels or only the current one               |
| `inTransaction()`                                | Returns `true` if inside a transaction                    |

Match each `beginTransaction()` with a `commit()` or `rollBack(allTransactions: false)`.
`rollBack(allTransactions: true)` closes all Hector-managed levels at once.

---

## Managing multiple connections

Use the `ConnectionSet` class to register and retrieve multiple named `Connection` instances.

### ConnectionSet API

| Method                                           | Description                                                       |
|--------------------------------------------------|-------------------------------------------------------------------|
| `addConnection(Connection)`                      | Register a `Connection` instance                                  |
| `hasConnection(string)`                          | Check if a connection with the given name exists                  |
| `getConnection(string $name = DEFAULT)`          | Retrieve a named connection or the default one                    |
| `transaction(callable $work, int $attempts = 1)` | Run the callback in a transaction on every connection (since 1.6) |
| `rollBack(?bool $allTransactions = null)`          | Forward the rollback scope to every connection                    |

> ⚠️ **Warning**: `ConnectionSet::transaction()` is not a distributed transaction. Connections are committed one after
> the other: if a commit fails, the connections already committed are not rolled back.

With `attempts`, the transaction is retried on every connection when any of them reports a retryable failure. No
retry happens if a transaction was already active on one of the connections.

### Usage example

```php
use Hector\Connection\Connection;
use Hector\Connection\ConnectionSet;

$set = new ConnectionSet();
$set->addConnection(new Connection('mysql:host=localhost;dbname=app', name: 'default'));
$set->addConnection(new Connection('mysql:host=replica;dbname=app', name: 'replica'));

// Get default connection (name = 'default')
$main = $set->getConnection();

// Get named connection
$replica = $set->getConnection('replica');

// Check existence
$set->hasConnection('replica'); // true
$set->hasConnection('unknown'); // false
```

---

## Query logging

To help debug and optimize queries, you can enable logging using the built-in `Logger` class. This logger collects
detailed information for each executed SQL statement, including execution time and stack trace.

> ⚠️ **Warning**: Logging should be disabled in production environments to avoid performance penalties and potential
> data exposure.

### Logger API

| Class      | Method                   | Description                        |
|------------|--------------------------|------------------------------------|
| `Logger`   | `getLogs(): LogEntry[]`  | Retrieve captured query logs       |
| `LogEntry` | `getStatement(): string` | Executed SQL query                 |
|            | `getParameters(): array` | Parameters bound to the query      |
|            | `getDuration(): float`   | Execution time in milliseconds     |
|            | `getTrace(): array`      | PHP stack trace of query execution |

### Usage example

```php
use Hector\Connection\Log\Logger;

$logger = new Logger();
$connection = new Connection('mysql:host=localhost;dbname=app', logger: $logger);
$connection->fetchOne('SELECT * FROM users WHERE id = ?', [1]);

foreach ($logger->getLogs() as $log) {
    echo $log->getStatement();
    print_r($log->getParameters());
    echo $log->getDuration() . "ms\n";
}
```

Since 1.7, [date/time parameters](#datetime-parameters) are logged as the converted value sent to the database.

---

## Driver information

The `Connection` class can return introspective metadata about the current PDO driver in use via `getDriverInfo()`.

```php
$driverInfo = $connection->getDriverInfo();

echo $driverInfo->getDriver();   // e.g. 'mysql'
echo $driverInfo->getVersion();  // e.g. '8.0.32'

$capabilities = $driverInfo->getCapabilities();
$capabilities->hasJson();        // true
```

### DriverInfo API

| Method                                | Description                                                      |
|---------------------------------------|------------------------------------------------------------------|
| `getDriver(): string`                 | Name of the underlying PDO driver                                |
| `getVersion(): string`                | Version string of the driver                                     |
| `getCapabilities()`                   | Returns `DriverCapabilities` object                              |
| `isRetryable(Throwable $error): bool` | Whether the error is a transient concurrency failure (since 1.6) |

### DriverCapabilities API

Since **1.7**, third-party `DriverCapabilities` implementations must implement `hasForShare()`. Return `true`
for `FOR SHARE` syntax, or `false` for `LOCK IN SHARE MODE` or no [shared locks](query.md#shared-locks).

| Method                       | Description                                 |
|------------------------------|---------------------------------------------|
| `hasLock(): bool`            | Whether SQL `FOR UPDATE` is supported       |
| `hasLockAndSkip(): bool`     | Whether `SKIP LOCKED` is supported          |
| `hasForShare(): bool`        | Whether the `FOR SHARE` syntax is supported for shared row locks, instead of `LOCK IN SHARE MODE` (since 1.7) |
| `hasWindowFunctions(): bool` | Whether SQL window functions are supported  |
| `hasJson(): bool`            | Whether native JSON functions are supported |
| `hasStrictMode(): bool`      | Whether strict SQL mode is enforced         |
| `hasGeneratedColumns(): bool` | Support for `GENERATED ALWAYS AS (...) STORED` (since 1.7) |
| `hasVirtualGeneratedColumns(): bool` | Support for VIRTUAL in addition to STORED (since 1.7) |
| `hasCheckConstraints(): bool` | Whether the engine/version enforces CHECK constraints (since 1.5) |
| `hasDropCheck(): bool` | Whether native `ALTER TABLE ... DROP CHECK` syntax is supported (since 1.5) |
| `hasUpsert(): bool` | Whether a native, atomic upsert is supported (since 1.7) |
| `hasInsertRowAlias(): bool` | Whether `INSERT ... VALUES (...) AS alias` is supported (since 1.7) |

Since **1.7**, `hasUpsert()` returns `true` on MySQL, MariaDB, SQLite **3.24.0+** and PostgreSQL **9.5+**, and
`hasInsertRowAlias()` returns `true` on MySQL **8.0.19+** only, where the row alias replaces the deprecated `VALUES()`
function of `ON DUPLICATE KEY UPDATE`. Vitess and unknown engines return `false` for both.
Third-party `DriverCapabilities` implementations must implement both [upsert](query.md#upsert) methods.
The interface describes the engines supported by Hector and can gain methods in minor releases.

**Interface change:** third-party `DriverCapabilities` implementations must implement both CHECK methods.
Return `false` when support cannot be established.

MySQL **8.0.16+** returns `true` for both. MariaDB **10.2.1+**, SQLite and PostgreSQL return `true` for CHECK
support and `false` for `DROP CHECK`: MariaDB/PostgreSQL use `DROP CONSTRAINT`, while SQLite requires a rebuild.
Older MySQL/MariaDB versions, Vitess and unknown engines return `false` for both.
These capabilities describe engine support, not session overrides. PostgreSQL has native support but no Hector
schema-plan compiler. See [CHECK compilation](plan.md#check-constraints) for online/offline usage.

### Generated column capabilities

Since **1.7**, `hasGeneratedColumns()` is part of `DriverCapabilities` (previously SQLite-only).
Third-party implementations must provide both `hasGeneratedColumns()` and `hasVirtualGeneratedColumns()`.

| Server | STORED | VIRTUAL |
|--------|--------|---------|
| MySQL 5.7.6+, MariaDB 10.2.1+, SQLite 3.31.0+ | Yes | Yes |
| PostgreSQL 12–17 | Yes | No |
| PostgreSQL 18+ | Yes | Yes |
| Older versions, Vitess, unknown engines or versions | No | No |

These methods describe server syntax. MariaDB's older `PERSISTENT` syntax is outside this contract.
PostgreSQL support here does not imply a PostgreSQL schema compiler. See
[generated columns](plan.md#generated-columns) for compilation checks and `ALTER TABLE` restrictions.

---

## Installation

```bash
composer require hectororm/connection
```
