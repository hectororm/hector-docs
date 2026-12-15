---
breadcrumb:
  - Components
  - Query Builder
summary-order: 3;1
keywords:
  - query-builder
  - select
  - insert
  - update
  - upsert
  - delete
  - where
  - join
  - sort
---

# 🔨 Query

> ℹ️ **Note**: While the Query Builder component is part of the **Hector ORM** ecosystem, it is available as a
> standalone package: [`hectororm/query`](https://github.com/hectororm/query).
> You can find it on [Packagist](https://packagist.org/packages/hectororm/query).
> You can use it independently of the ORM, in any PHP application. 🎉

The `QueryBuilder` in **Hector ORM** provides a fluent, object-oriented API to construct and execute SQL queries. It is
designed to streamline the building of `SELECT`, `INSERT`, `UPDATE`, `DELETE`, and `UNION` queries, while maintaining
control and readability in your codebase.

## Initialization

You can initialize the `QueryBuilder` using a `Connection` object. This setup allows you to immediately start crafting
your queries.

```php
use Hector\Connection\Connection;
use Hector\Query\QueryBuilder;

$connection = new Connection('...');
$queryBuilder = new QueryBuilder($connection);

$result = $queryBuilder
    ->select('table')
    ->where('field1', 'foo')
    ->where('field2', '>=', 2)
    ->fetchAll();
```

## Query types

The library provides specific classes for each query type. Each of these classes implements the `StatementInterface`,
enabling you to manually build the query and bind parameters.

* `Hector\Query\Select`
* `Hector\Query\Insert`
* `Hector\Query\Update`
* `Hector\Query\Upsert` (since 1.7)
* `Hector\Query\Delete`
* `Hector\Query\Union`

### Specifying the table

Use `from()` to define the target table for your query:

```php
$queryBuilder->from('users');
// SELECT * FROM users

$queryBuilder->from('users', 'u');
// SELECT * FROM users AS u

// Multiple tables (implicit join)
$queryBuilder
    ->from('users', 'u')
    ->from('profiles', 'p')
    ->where('u.id', '=', 'p.user_id');
```

### Example

```php
use Hector\Connection\Bind\BindParamList;
use Hector\Connection\Connection;
use Hector\Query\Select;

$select = new Select();
$select
    ->from('table')
    ->where('field', 'value');

$binds = new BindParamList();
$statement = $select->getStatement($binds);

$connection = new Connection('...');
$result = $connection->fetchAll($statement, $binds);
```

---

## Conditions

Both `WHERE` and `HAVING` clauses are supported using the same API. Simply switch the method prefix.

### Where / Having

Two-argument form: column, value (implicit "=" operator):

```php
use Hector\Query\QueryBuilder;

$queryBuilder
    ->from('table', 'alias')
    ->where('field', 'value');
```

Three-argument form (column, operator, value) :

```php
use Hector\Query\QueryBuilder;

$queryBuilder
    ->from('table', 'alias')
    ->where('field', '=', 'value')
    ->orWhere('field', '>=', 10);
```

> 🆕 **Info**: *Since version 1.7*
>
> `DateTimeInterface` objects are accepted wherever a value is bound: conditions, `BETWEEN`, `IN` lists and
> assigned values. The connection converts them to its date/time format and storage timezone when the query runs.
> See [Date/time parameters](connection.md#datetime-parameters).
>
> ```php
> $queryBuilder
>     ->from('events')
>     ->where('starts_at', '>=', new DateTimeImmutable('today'))
>     ->whereBetween('created_at', $from, $to);
> ```

### Grouped conditions

You can pass a `Closure` to `where()` or `having()` to create grouped conditions wrapped in parentheses. The closure
receives a `Conditions` object (`Hector\Query\Statement\Conditions`) as its first argument, which exposes the same
`where()` / `having()` methods:

```php
use Hector\Query\Statement\Conditions;

$queryBuilder
    ->from('users')
    ->where(function (Conditions $conditions): void {
        $conditions->where('age', '>=', 18);
        $conditions->orWhere('role', 'admin');
    })
    ->where('active', true);
// WHERE ( age >= ? OR role = ? ) AND active = ?
```

This is useful for combining `OR` conditions without affecting the rest of the query:

```php
$queryBuilder
    ->from('products')
    ->where('in_stock', true)
    ->where(function (Conditions $conditions): void {
        $conditions->where('category', 'electronics');
        $conditions->orWhere('price', '<', 10);
    });
// WHERE in_stock = ? AND ( category = ? OR price < ? )
```

The same pattern works with `orWhere()`, `having()`, and `orHaving()`:

```php
$queryBuilder
    ->from('orders')
    ->column('customer_id')
    ->column('SUM(amount)', 'total')
    ->groupBy('customer_id')
    ->having(function (Conditions $conditions): void {
        $conditions->having('total', '>', 1000);
        $conditions->orHaving('total', '<', 100);
    });
// HAVING ( total > ? OR total < ? )
```

> 💡 **Tip**: Type-hinting the closure parameter as `Conditions` enables full autocompletion in your IDE.

### Condition shortcuts

Several convenience methods are provided:

```php
$queryBuilder->whereIn('id', [1, 2, 3]);
$queryBuilder->whereNotBetween('age', 18, 30);
$queryBuilder->whereGreaterThan('score', 50);
$queryBuilder->whereExists(new Select(...));
$queryBuilder->whereContains('name', 'john');
```

Full list:

* `whereIn($column, array $values)`
* `whereNotIn($column, array $values)`
* `whereBetween($column, $value1, $value2)`
* `whereNotBetween($column, $value1, $value2)`
* `whereGreaterThan($column, $value)`
* `whereGreaterThanOrEqual($column, $value)`
* `whereLessThan($column, $value)`
* `whereLessThanOrEqual($column, $value)`
* `whereExists($statement)`
* `whereNotExists($statement)`
* `whereContains($column, $string)`
* `whereStartsWith($column, $string)`
* `whereEndsWith($column, $string)`

> 🆕 **Info**: *Since version 1.4*
>
> An empty array passed to `whereIn()`/`whereNotIn()` (and their `having*` counterparts) now emits a constant
> condition instead of invalid SQL: an empty `IN` becomes `1 = 0` (always false) and an empty `NOT IN` becomes
> `1 = 1` (always true).

All `where*` methods have their `having*` counterparts for filtering grouped results:

```php
$queryBuilder
    ->from('orders')
    ->column('customer_id')
    ->column('SUM(amount)', 'total')
    ->groupBy('customer_id')
    ->having('total', '>', 1000)
    ->orHaving('total', '<', 100);
```

Available:

* `having()`
* `orHaving()`
* `havingIn()`
* `havingNotIn()`
* `havingBetween()`
* `havingNotBetween()`,
* `havingGreaterThan()`
* `havingGreaterThanOrEqual()`
* `havingLessThan()`
* `havingLessThanOrEqual()`,
* `havingExists()`
* `havingNotExists()`
* `havingContains()`
* `havingStartsWith()`
* `havingEndsWith()`.

---

## Selecting columns

You can customize the columns returned by your query:

```php
$queryBuilder
    ->from('users')
    ->column('name')
    ->column('email', 'user_email');
// SELECT name, email AS user_email FROM users

$queryBuilder->resetColumns();
$queryBuilder->columns(['id', 'name', 'created_at']);
// SELECT id, name, created_at FROM users
```

## Grouping results

To group query results:

```php
$queryBuilder
    ->from('products')
    ->column('category_id')
    ->column('COUNT(*)', 'count')
    ->groupBy('category_id')
    ->groupBy('status');
// SELECT category_id, COUNT(*) AS count FROM products GROUP BY category_id, status

$queryBuilder->resetGroups();
$queryBuilder->groupByWithRollup();
// Adds WITH ROLLUP modifier (MySQL)
```

## Ordering results

Sort your result set with `orderBy()`:

```php
$queryBuilder
    ->from('posts')
    ->orderBy('created_at', 'DESC')
    ->orderBy('name', 'ASC');
// SELECT * FROM posts ORDER BY created_at DESC, name ASC

$queryBuilder->resetOrder();
$queryBuilder->random();
// SELECT * FROM posts ORDER BY RAND()      (MySQL/MariaDB)
// SELECT * FROM posts ORDER BY RANDOM()    (SQLite, PostgreSQL)
```

> 🆕 **Info**: *Since version 1.4*
>
> `random()` is now driver-aware: it emits `RAND()` on MySQL/MariaDB and `RANDOM()` on SQLite and
> PostgreSQL, via the `Hector\Query\Statement\RandomFunction` statement. Previously a fixed `RAND()` was
> emitted, which is invalid on SQLite/PostgreSQL.

## Sorting

> 🆕 **Info**: *Since version 1.3*

The `Sort` namespace provides type-safe, composable sorting objects. This is especially useful when sort parameters come
from user input (e.g. `?sort=title:desc`) and need to be validated before being applied to a query.

### Sort objects

The `SortInterface` defines a single method: `apply(QueryBuilder $builder): void`. Two implementations are provided:

```php
use Hector\Query\Sort\Sort;
use Hector\Query\Sort\MultiSort;

// Single sort
$sort = new Sort('title', 'ASC');
$sort->apply($builder);

// Multiple sorts
$sort = new MultiSort(
    new Sort('title', 'ASC'),
    new Sort('id', 'DESC'),
);
$sort->apply($builder);
```

The `QueryBuilder` also provides a fluent shortcut:

```php
$builder->applySort($sort);
```

> ℹ️ `applySort()` is **additive**: it appends the sort to the existing order. To replace the existing order, call
`resetOrder()` first:
> ```php
> $builder->resetOrder()->applySort($sort);
> ```

### SortConfig

`SortConfig` parses and validates sort parameters from HTTP query strings. It lets you control which columns are
sortable, map public parameter names to real column names, and optionally lock sort directions.

```php
use Hector\Query\Sort\SortConfig;

$sortConfig = new SortConfig(
    allowed: ['title', 'created_at', 'id'],
    default: ['title'],
);

// Resolve from query params: ?sort=created_at:desc
$sort = $sortConfig->resolve($request->getQueryParams());
$builder->resetOrder()->applySort($sort);
```

#### Constructor parameters

| Parameter    | Type     | Default  | Description                                                    |
|--------------|----------|----------|----------------------------------------------------------------|
| `allowed`    | `array`  | required | Allowed sort columns (see [Allowed formats](#allowed-formats)) |
| `default`    | `array`  | required | Default sort in `column:dir` format (e.g. `['title:desc']`)    |
| `defaultDir` | `string` | `ASC`    | Direction used when not specified by the user or the mapping   |
| `sortParam`  | `string` | `sort`   | Query parameter name to read from                              |

#### Allowed formats

The `allowed` parameter accepts several formats:

```php
// Simple: column name as-is, user can choose direction
$config = new SortConfig(
    allowed: ['title', 'created_at', 'id'],
    default: ['title'],
);

// Column mapping: expose a public name, map to real column
$config = new SortConfig(
    allowed: ['name' => 'user_name', 'date' => 'created_at'],
    default: ['name'],
);

// Locked direction: the mapping includes :dir, user cannot override it
$config = new SortConfig(
    allowed: ['status' => 'create_time:desc'],
    default: ['status'],
);

// Multi-column mapping: one public name maps to multiple ORDER BY columns
$config = new SortConfig(
    allowed: ['status' => ['status', 'create_time:desc']],
    default: ['status'],
);
```

#### Direction control: free vs. locked

The direction is determined by the **presence of `:dir` in the mapping value**:

| Mapping value              | Direction  | Description                                                                          |
|----------------------------|------------|--------------------------------------------------------------------------------------|
| `'column'` (no dir)        | **Free**   | User chooses with `?sort=col:asc` or `:desc`. Falls back to `defaultDir` if omitted. |
| `'column:desc'` (with dir) | **Locked** | Direction is fixed. User's requested direction is ignored.                           |

For multi-column mappings, each column follows its own rule:

```php
$config = new SortConfig(
    allowed: [
        'create_time' => 'review_id',                     // free direction
        'status' => ['status', 'create_time:desc'],        // status=free, create_time=locked DESC
    ],
    default: ['create_time:desc'],
    defaultDir: 'asc',
);
```

| User request            | Generated ORDER BY                       | Explanation                                    |
|-------------------------|------------------------------------------|------------------------------------------------|
| `?sort=create_time:asc` | `ORDER BY review_id ASC`                 | Free: user direction applied                   |
| `?sort=create_time`     | `ORDER BY review_id ASC`                 | Free: `defaultDir` (asc) applied               |
| `?sort=status:asc`      | `ORDER BY status ASC, create_time DESC`  | status=free (asc), create_time=locked (desc)   |
| `?sort=status:desc`     | `ORDER BY status DESC, create_time DESC` | status=free (desc), create_time=locked (desc)  |
| `?sort=status`          | `ORDER BY status ASC, create_time DESC`  | status=free (`defaultDir`), create_time=locked |
| `?sort=unknown`         | `ORDER BY review_id DESC`                | Invalid: falls back to default                 |
| *(no param)*            | `ORDER BY review_id DESC`                | No param: falls back to default                |

#### Default sort format

Default sort items use the `column:dir` string format. Each item must match a key in `allowed`:

```php
// Single default
$config = new SortConfig(allowed: ['title', 'id'], default: ['title']);

// With explicit direction
$config = new SortConfig(allowed: ['title', 'id'], default: ['title:desc']);

// Multi-column default
$config = new SortConfig(allowed: ['title', 'id'], default: ['title', 'id:desc']);
```

#### Supported URL formats

- Single: `?sort=title:asc`
- Multiple: `?sort[]=title:asc&sort[]=id:desc`
- Without direction (uses `defaultDir`): `?sort=title`

### Custom sort implementations

Implement `SortInterface` for custom sorting logic:

```php
use Hector\Query\Sort\SortInterface;
use Hector\Query\QueryBuilder;

class RandomSort implements SortInterface
{
    public function apply(QueryBuilder $builder): void
    {
        $builder->orderBy('RAND()');
    }
}

class NullsLastSort implements SortInterface
{
    public function __construct(
        private string $column,
        private string $dir = 'ASC',
    ) {}

    public function apply(QueryBuilder $builder): void
    {
        $builder->orderBy(sprintf('%s IS NULL', $this->column), 'ASC');
        $builder->orderBy($this->column, $this->dir);
    }
}
```

## Limiting results

Control pagination using `limit()` and `offset()`:

```php
$queryBuilder->limit(10);
$queryBuilder->offset(20);
$queryBuilder->resetLimit();
```

## Assigning values

When building `INSERT` or `UPDATE` queries, use:

```php
$queryBuilder
    ->assign('name', 'Alice')
    ->assign('email', 'alice@example.com');

$queryBuilder->resetAssignments();
```

Or in bulk:

```php
$queryBuilder->assigns([
    'name' => 'Alice',
    'email' => 'alice@example.com'
]);
```

You can also pass a `StatementInterface` to `assigns()` for more advanced use cases.

## Joins

Join tables with the following methods:

```php
$queryBuilder->innerJoin('users', 'users.id = posts.user_id', 'u');
$queryBuilder->leftJoin('categories', 'categories.id = posts.category_id');
$queryBuilder->rightJoin('tags', 'tags.id = posts.tag_id');

$queryBuilder->resetJoin();
```

---

## Unions

The `Union` class allows combining multiple `SELECT` queries:

```php
use Hector\Query\Select;
use Hector\Query\Union;

$select1 = (new Select())->from('customers')->column('name');
$select2 = (new Select())->from('suppliers')->column('name');

$union = new Union();
$union->addSelect($select1, $select2);
```

`Union` also implements `StatementInterface`, allowing you to bind and execute it like any other query.

### Executing a union

```php
use Hector\Connection\Bind\BindParamList;

$binds = new BindParamList();
$statement = $union->getStatement($binds);

// Execute via connection
foreach ($connection->fetchAll($statement, $binds) as $row) {
    echo $row['name'];
}
```

### Union All (with duplicates)

```php
$union = new Union();
$union->addSelect($select1, $select2);
$union->all(); // UNION ALL instead of UNION
```

---

## Fetching results

Use the following methods to retrieve data:

```php
$queryBuilder->fetchOne();      // ?array - first row
$queryBuilder->fetchAll();      // Generator - all rows
$queryBuilder->fetchColumn();   // Generator - specific column
```

> 💡 **Tip**: `fetchAll()` and `fetchColumn()` return a `Generator`. Refer to PHP
> documentation: [https://www.php.net/manual/en/class.generator.php](https://www.php.net/manual/en/class.generator.php)

> ⚠️ **Warning**: Since **1.7.1**, `fetchAll()` and `fetchColumn()` fetch rows from PDO as you iterate, so the result
> stays active on the connection until the generator is exhausted or released. Meanwhile, with unbuffered MySQL
> queries, any other query on that connection throws a `PDOException` (error 2014); on SQLite, rows written through
> that connection may or may not be yielded. Collect the rows first when the loop queries or writes through the same
> connection:
>
> ```php
> $rows = iterator_to_array($queryBuilder->fetchAll(), false);
> ```

To lock the fetched rows until the end of the transaction, see [Locking rows](#locking-rows).

## Counting results

Quickly count the results of a query:

```php
$count = $queryBuilder
    ->from('table')
    ->where('status', 'active')
    ->count();

$rows = $queryBuilder->fetchAll();
```

This method resets column selection, limit, and order, but does not mutate the original query builder.

## Distinct values

Use `distinct()` to eliminate duplicates:

```php
$queryBuilder
    ->from('users')
    ->distinct()
    ->fetchAll();
```

## Existence check

Determine if any row matches the conditions:

```php
$exists = $queryBuilder
    ->from('users')
    ->where('email', 'alice@example.com')
    ->exists();
```

Does not alter the query builder instance.

---

## Shortcuts for Insert / Update / Delete

You can execute data manipulation directly:

```php
$queryBuilder->insert([
    'name' => 'Alice',
    'email' => 'alice@example.com'
]);

$queryBuilder->update([
    'status' => 'inactive'
]);

$queryBuilder->delete();
```

You may also use a subquery for insert:

```php
$queryBuilder->insert((new Select())->from('source_table'));
```

### Ignoring duplicates

Use `ignore()` to skip rows that would cause duplicate key violations:

```php
$queryBuilder
    ->from('users')
    ->ignore()
    ->insert([
        'email' => 'alice@example.com',
        'name' => 'Alice'
    ]);
// INSERT IGNORE INTO users ...
```

These shortcut methods do not affect the `QueryBuilder` instance, so it remains reusable for further operations.

### Upsert

> 🆕 **Info**: *Since version 1.7*

Use `upsert()` to insert rows and update the ones that already exist, in a single atomic statement. This is the usual
need of imports and synchronization tasks, without a preliminary existence check:

```php
$affected = $queryBuilder
    ->from('users')
    ->upsert(
        [
            ['external_id' => 'A', 'name' => 'First', 'source' => 'import'],
            ['external_id' => 'B', 'name' => 'Second', 'source' => 'import'],
        ],
        uniqueBy: ['external_id'],
        update: ['name'],
    );
```

Existing rows get their `name` updated and keep their `source`; missing rows are inserted with all three columns.

| Parameter   | Description                                                                                           |
|-------------|-------------------------------------------------------------------------------------------------------|
| `$rows`     | Rows of values indexed by column name. A single row is accepted as well.                              |
| `$uniqueBy` | Columns identifying a conflict. Composite keys are supported.                                         |
| `$update`   | Columns to update on conflict. Omitted or `null`: every inserted column except the `$uniqueBy` ones.  |

With an empty `$update` list (or when the rows only hold the `$uniqueBy` columns), missing rows are inserted and
existing rows are left untouched.

All values are bound as parameters, and column names are quoted with the driver's identifier quote. A
`StatementInterface` value (e.g. `new Raw('CURRENT_TIMESTAMP')`) is rendered as is. For placeholders in a `Raw`
value, supply the parameters with `bind()` before calling `upsert()`.

The generated SQL depends on the driver and its version:

| Driver                        | Generated SQL                                                                    |
|-------------------------------|----------------------------------------------------------------------------------|
| MySQL 8.0.19+                 | ``INSERT ... VALUES ... AS `hector_upsert` ON DUPLICATE KEY UPDATE `name` = `hector_upsert`.`name` `` |
| MySQL before 8.0.19, MariaDB  | ``INSERT ... VALUES ... ON DUPLICATE KEY UPDATE `name` = VALUES(`name`)``          |
| PostgreSQL 9.5+, SQLite 3.24+ | `INSERT ... VALUES ... ON CONFLICT ( "external_id" ) DO UPDATE SET "name" = excluded."name"` |

Any other driver or version (including Vitess) throws a `RuntimeException`: there is no fallback to a non-atomic
"read then write" sequence.

> ⚠️ **Warning**: The table must have a primary key or unique index on the `$uniqueBy` columns.
>
> * **PostgreSQL / SQLite** fail with an SQL error when no uniqueness constraint matches `$uniqueBy`.
> * **MySQL / MariaDB do not honor `$uniqueBy`**: the conflict is detected on *any* primary key or unique index of
>   the table. Without such an index, rows are silently inserted as duplicates; with several unique indexes, a row
>   may be updated because of another one than the one you expect.

#### Input rules

* All rows must have the same columns; their order may differ from one row to another. A row with a missing or an
  additional column throws an `InvalidArgumentException`: values are never completed with `NULL`.
* `$uniqueBy` must not be empty, and the `$uniqueBy` and `$update` columns must be part of the rows.
* `$update` is a list of column names. Custom values on update (`'column' => $value`, `Increment`, ...) are not
  supported.
* Column names are quoted as a single identifier: do not qualify them with the table name.
* With no rows, `upsert()` returns `0` without running any query.

#### Affected rows

The returned count is the one reported by the driver. It does not tell inserted and updated rows apart in a portable
way:

| Driver              | Inserted row | Updated row | Existing row already holding the same values |
|---------------------|--------------|-------------|----------------------------------------------|
| MySQL / MariaDB     | 1            | 2           | 0                                            |
| PostgreSQL / SQLite | 1            | 1           | 1                                            |

With an empty `$update` list, only the inserted rows are counted, on every driver.

#### Upsert, `ignore()` or application-level logic?

| Approach                              | Existing rows  | Statements          | Concurrency                                |
|---------------------------------------|----------------|---------------------|--------------------------------------------|
| `upsert()`                            | Updated        | One, multi-row      | Atomic, handled by the database            |
| `ignore()->insert()`                  | Left untouched | One, single row     | Atomic, handled by the database            |
| `fetchOne()` then insert or update    | Updated        | Two or more per row | Needs a transaction and a lock, or a retry |

Prefer `upsert()` when existing rows must be updated. `ignore()` cannot update them, and on MySQL/MariaDB
`INSERT IGNORE` also turns other errors (such as invalid values) into warnings. Keep application-level logic for
what a single statement cannot express, such as a decision depending on the current row or entity lifecycle events.

> ⚠️ **Warning**: This is a query-level operation. No entity is hydrated or refreshed, no per-entity lifecycle event
> is triggered, and values are sent as given, without ORM type conversion.

> 💡 **Tip**: Things to keep in mind:
>
> * **Batch size**: rows are sent in a single statement, and engines limit the number of bound parameters and the
>   size of a statement. Split large imports yourself, e.g. with `array_chunk()`.
> * **Duplicate keys in the same call**: PostgreSQL rejects a statement holding two rows with the same `$uniqueBy`
>   values. Deduplicate the rows first rather than relying on the behavior of the other engines.
> * **Last insert ID**: its value after an upsert is not portable. Read the rows back when you need their keys.

The same query can be built without a `QueryBuilder`, with the `Upsert` statement:

```php
use Hector\Connection\Bind\BindParamList;
use Hector\Query\Upsert;

$upsert = (new Upsert())
    ->from('users')
    ->rows([['external_id' => 'A', 'name' => 'First']])
    ->uniqueBy(['external_id'])
    ->update(['name']);

$binds = new BindParamList();
$sql = $upsert->getStatement($binds, $connection->getDriverInfo());
```

Without `DriverInfo`, the statement uses the MySQL `VALUES()` form.

### <span id="atomic-increment--decrement">Atomic increment / decrement</span>

> 🆕 **Info**: *Since version 1.6*

Use `Increment` and `Decrement` as assignment values to update a column relative to its current value, in a single
`UPDATE` statement and without reading the row first. This avoids lost updates when concurrent requests modify the
same counter, stock or quota:

```php
use Hector\Query\Statement\Decrement;
use Hector\Query\Statement\Increment;

$affected = $queryBuilder
    ->from('products')
    ->where('id', 42)
    ->where('stock', '>=', 5)
    ->update([
        'stock' => new Decrement(5),
        'reserved' => new Increment(5),
        'updated_at' => $now,
    ]);
// UPDATE products SET stock = stock - :_h_0, reserved = reserved + :_h_1, updated_at = :_h_2
// WHERE id = :_h_3 AND stock >= :_h_4

if (0 === $affected) {
    // Not enough stock left: nothing was reserved
}
```

The amount defaults to `1` and is always bound as a parameter. It accepts an `int`, a finite `float` or a numeric
string; negative amounts and zero are allowed. Any other value (`NAN`, `INF`, `'abc'`, ...) throws an
`InvalidArgumentException`.

The column is rendered exactly as written in the assignment key, on both sides of the `=`. To quote it with the
driver's identifier quote, use the list form with a `Quoted` column:

```php
use Hector\Query\Statement\Quoted;

$queryBuilder->from('products')->where('id', 42)->update([
    [new Quoted('stock'), new Decrement(1)],
]);
// UPDATE products SET `stock` = `stock` - :_h_0 WHERE id = :_h_1
```

`Increment` and `Decrement` are only valid as `UPDATE` assignment values: using them in an `INSERT` or in a condition
throws an `InvalidArgumentException`.

> ⚠️ **Warning**: These are query-level operations. Entities already loaded through the ORM are not refreshed, and no
> per-entity lifecycle event is triggered.

> 💡 **Tip**: Things to keep in mind:
>
> * **Affected rows**: MySQL/MariaDB report rows actually *changed*, while SQLite reports rows *matched*. An amount of
>   `0` therefore returns `0` on MySQL/MariaDB.
> * **Precision**: a `float` is converted to a string by PHP before being sent to the database. For `DECIMAL` columns,
>   pass a numeric string (e.g. `new Increment('0.10')`) to keep exact precision.
> * **Unsigned columns**: decrementing an `UNSIGNED` column below zero fails on MySQL/MariaDB in strict mode. Guard the
>   update with a condition (e.g. `where('stock', '>=', $amount)`) and check the affected-row count.

---

## Locking rows

> 🆕 **Info**: *Since version 1.7*

Use `forUpdate()` to lock the selected rows with a `FOR UPDATE` clause. The rows stay locked until the end of the
transaction, so concurrent transactions cannot modify them in the meantime: this is the building block of
read-modify-write operations.

```php
$connection->transaction(function (Connection $connection): void {
    // Lock the row, waiting for concurrent transactions to release it
    $account = (new QueryBuilder($connection))
        ->from('accounts')
        ->where('id', 1)
        ->forUpdate()
        ->fetchOne();

    // Modify and save
    (new QueryBuilder($connection))
        ->from('accounts')
        ->where('id', 1)
        ->update(['balance' => $account['balance'] - 100]);
});
```

The lock is part of the builder state, like conditions or limits. It applies to `fetchOne()`, `fetchAll()` and
`fetchColumn()`.

> ⚠️ **Warning**: Locking requires an active transaction. Outside a transaction, each query is committed on its own
> and the lock is released as soon as the query ends.

> 💡 **Tip**: For a simple arithmetic change such as the one above, an
> [atomic increment / decrement](#atomic-increment--decrement) does the same in a single statement, without locking.

### Skip locked rows

By default, `forUpdate()` emits a blocking `FOR UPDATE`: if another transaction holds a lock on a selected row, the
query waits for it to be released (or fails with a lock wait timeout).

With `skipLocked: true`, on databases that support it (MySQL 8.0+, MariaDB 10.6+, PostgreSQL 9.5+), `SKIP LOCKED` is
added to the clause. Rows already locked by another transaction are then **excluded from the result** instead of being
waited for: `fetchOne()` returns `null` for an existing row locked elsewhere.

This is what you want for queue consumers (each worker picks rows that nobody else is processing), but **not** for
read-modify-write operations (balances, counters, sessions…), where a locked row would wrongly look missing.

```php
// Queue consumer: grab pending jobs not already taken by another worker
$jobs = $queryBuilder
    ->from('jobs')
    ->where('status', 'pending')
    ->limit(10)
    ->forUpdate(skipLocked: true)
    ->fetchAll();
```

On drivers without `SKIP LOCKED` support (e.g. MySQL < 8.0, MariaDB < 10.6), a plain, blocking `FOR UPDATE` is emitted.

### Shared locks

Use `forShare()` to lock the selected rows in share mode. Other transactions can still read the rows and take shared
locks on them, but cannot modify, delete or lock them for update until the end of the transaction. This suits checks
that must stay true while the transaction runs, without blocking other readers:

```php
$connection->transaction(function (Connection $connection): void {
    // The customer cannot be deleted or modified until the order is committed
    $customer = (new QueryBuilder($connection))
        ->from('customers')
        ->where('id', 1)
        ->forShare()
        ->fetchOne();

    if (null === $customer || 'active' !== $customer['status']) {
        throw new RuntimeException('Customer not available');
    }

    (new QueryBuilder($connection))->from('orders')->insert(['customer_id' => 1]);
});
```

The emitted clause depends on the database:

| Database               | `forShare()`         | `forShare(skipLocked: true)`     |
|------------------------|----------------------|----------------------------------|
| MySQL 8.0+             | `FOR SHARE`          | `FOR SHARE SKIP LOCKED`          |
| MySQL < 8.0            | `LOCK IN SHARE MODE` | `LOCK IN SHARE MODE`             |
| MariaDB < 10.6         | `LOCK IN SHARE MODE` | `LOCK IN SHARE MODE`             |
| MariaDB 10.6+          | `LOCK IN SHARE MODE` | `LOCK IN SHARE MODE SKIP LOCKED` |
| PostgreSQL 9.5+        | `FOR SHARE`          | `FOR SHARE SKIP LOCKED`          |
| SQLite                 | *(none)*             | *(none)*                         |

`skipLocked` behaves as with `forUpdate()`: rows locked for update by another transaction are skipped instead of waited
for, when the database supports it.

`forUpdate()` and `forShare()` replace each other: the last call wins.

### Where the lock applies

The lock only applies to the rows fetched by `fetchOne()`, `fetchAll()` and `fetchColumn()`. It is never added to:

* `count()` and `exists()`;
* `getStatement()`, so a locked builder used as a subquery or in a union is not locked;
* [pagination](#integrated-pagination) queries (`paginate()`, `chunkPaginate()`): the builder itself keeps its lock.

SQLite has no row-level locking: no clause is emitted, and no error is raised. The whole database is locked by write
transactions instead.

Call `resetLock()` to remove the lock from the next queries of a builder:

```php
$queryBuilder->forUpdate();
$queryBuilder->resetLock(); // Next queries are not locked
```

### Releasing locks

A row lock cannot be released on its own: it is held until the end of the transaction, on commit or rollback. Keep
locking transactions short, and avoid slow work (HTTP calls, heavy processing…) between the locking query and the end
of the transaction.

> ⚠️ **Warning**: `resetLock()` does not release anything. It only removes the clause from the next queries of the
> builder: rows already locked stay locked until the end of the transaction.

With [nested transactions](connection.md#nested-transactions), which use savepoints:

* rolling back a nested transaction releases the locks acquired since its savepoint;
* committing a nested transaction does not: its locks are held until the outermost transaction ends.

> **Deprecated:** *Since version 1.7*, the `$lock` and `$skipLocked` parameters of `fetchOne()`, `fetchAll()` and
> `fetchColumn()` are deprecated and will be removed in 2.0. Locking with `lock: true` triggers an `E_USER_DEPRECATED`
> and keeps its previous behavior (an omitted `skipLocked` still means `SKIP LOCKED`). Use `forUpdate()` instead:
>
> | Before                                       | After                                           |
> |----------------------------------------------|-------------------------------------------------|
> | `fetchOne(lock: true)`                       | `forUpdate(skipLocked: true)->fetchOne()`       |
> | `fetchOne(lock: true, skipLocked: true)`     | `forUpdate(skipLocked: true)->fetchOne()`       |
> | `fetchOne(lock: true, skipLocked: false)`    | `forUpdate()->fetchOne()`                       |
>
> While both APIs exist, `lock: true` takes precedence over `forUpdate()` and `forShare()`.

---

## Integrated pagination

> 🆕 **Info**: *Since version 1.3*

The `QueryBuilder` provides a `paginate()` method that integrates directly with the [Pagination](pagination.md)
component. It automatically handles limit/offset and returns a pagination object.

```php
use Hector\Pagination\Request\OffsetPaginationRequest;

$request = new OffsetPaginationRequest(page: 3, perPage: 20);

$pagination = $queryBuilder
    ->from('users')
    ->where('active', true)
    ->orderBy('created_at', 'DESC')
    ->paginate($request);

// Access results
foreach ($pagination as $row) {
    echo $row['name'];
}

// Pagination metadata
$pagination->getCurrentPage();  // 3
$pagination->hasMore();         // true/false
$pagination->getTotal();        // null (not computed by default)
```

### With total count

Pass `withTotal: true` to compute the total count (requires an additional query):

```php
$pagination = $queryBuilder
    ->from('users')
    ->paginate($request, withTotal: true);

$pagination->getTotal();       // 1523
$pagination->getTotalPages();  // 77
```

### Supported request types

| Request Type              | Returns            |
|---------------------------|--------------------|
| `OffsetPaginationRequest` | `OffsetPagination` |
| `CursorPaginationRequest` | `CursorPagination` |
| `RangePaginationRequest`  | `RangePagination`  |

```php
use Hector\Pagination\Request\CursorPaginationRequest;

$request = new CursorPaginationRequest(
    perPage: 20,
    position: ['id' => 42],
);

$pagination = $queryBuilder
    ->from('users')
    ->orderBy('id')
    ->paginate($request);

$pagination->getNextPosition();  // ['id' => 62]
```

> ⚠️ **Cursor pagination requirements**
>
> Cursor (keyset) pagination seeks pages with `WHERE` conditions built from the `ORDER BY` columns, so the ordering must
> meet a few requirements:
>
> - **Total order.** The `ORDER BY` columns must be unique *together*: either a unique column, or a non-unique column
>   followed by a unique tie-breaker (typically the primary key). Ordering by a non-unique column alone — e.g.
>   `ORDER BY status` — **silently skips or duplicates rows** across pages. Use `ORDER BY status, id` instead.
> - **No `NULL` values** in the ordered columns.
> - **No columns whose sort order differs from their bound-parameter comparison.** The most common pitfall is a MySQL
>   `ENUM`: `ORDER BY enum_col` sorts by the ENUM's *declaration index*, while the cursor's `WHERE enum_col > :value`
>   (bound as a string) compares *lexicographically*. The two disagree, so rows are skipped. Order by a plain unique
>   column (such as the primary key) instead.
> - **Plain columns only.** Ordering expressions (e.g. `ORDER BY RAND()`) cannot be used as cursor keys.

### Chunk paginate

Use `chunkPaginate()` to iterate through all pages automatically. The callback receives two arguments — the page items
(plain array of rows) and the `PaginationInterface` for metadata. Return `false` to stop early.

```php
use Hector\Pagination\Request\CursorPaginationRequest;

$queryBuilder
    ->from('users')
    ->orderBy('id')
    ->chunkPaginate(
        new CursorPaginationRequest(perPage: 100),
        function (array $items, PaginationInterface $pagination) {
            foreach ($items as $row) {
                // Process each row...
            }
        },
    );
```

If the builder has a `limit()` set, `chunkPaginate()` honors it as a global maximum across all pages — it adjusts the
last page's per-page size so that the total number of processed rows never exceeds the limit.

This is more efficient than LIMIT/OFFSET for large datasets, especially with cursor pagination, because each page
starts where the previous one left off.

> 💡 **Tip**: See the [Pagination documentation](pagination.md) for details on pagination types, navigators, and response
> preparation.

---

## Installation

```bash
composer require hectororm/query
```
