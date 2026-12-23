---
breadcrumb:
  - ORM
  - Cache
summary-order: ;2
keywords:
  - cache
  - psr-16
  - schema
  - performance
---

# 💾 Cache

**Hector ORM** reads the database schema (tables, columns, primary keys, foreign keys, etc.) to map your entities.
This introspection is expensive, so the schema can be stored in a
[PSR-16 Simple Cache](https://www.php-fig.org/psr/psr-16/) and reused by the next requests.

Two different sets of metadata exist. Only the first one is stored in PSR-16:

| Metadata                                            | Location                    | Lifetime                                  |
|-----------------------------------------------------|-----------------------------|-------------------------------------------|
| Schema container (`Hector\Schema\SchemaContainer`)  | PSR-16 cache, if configured | Until you invalidate the cache entry      |
| Schema of a running ORM, and entity reflection data | Memory of the PHP process   | Until the process ends or creates a new ORM |

The factory class `Hector\Orm\OrmFactory` manages the PSR-16 entry. When it creates the ORM, it reads the schema
container from the cache entry `OrmFactory::CACHE_ORM_KEY` (`'HECTOR_ORM'`). If the entry is missing, it reads the
schema from the database and stores it.

> 💡 **Tip**: You can inject your own `Psr\SimpleCache\CacheInterface` into the factory to take full control over cache
> persistence (e.g. file-based, memory, Redis, etc.).

Example:

```php
use Hector\Orm\OrmFactory;
use Symfony\Component\Cache\Adapter\FilesystemAdapter;
use Symfony\Component\Cache\Psr16Cache;

$psr6Adapter = new FilesystemAdapter();
$cache = new Psr16Cache($psr6Adapter);

$orm = OrmFactory::orm(
    options: [...],
    connection: $connection,
    cache: $cache,
);
```

> 💡 **Tip**: See [Advanced configuration](configuration.md) for available `options`.

Without a cache, the factory reads the schema from the database each time it creates the ORM.

> ⚠️ **Warning**: The cache key is the same for every application. If several applications or databases share one
> cache store, give each of them its own cache namespace or prefix.

---

## Cache invalidation

Invalidate the cache entry whenever your database schema changes (e.g., after running migrations):

```php
use Hector\Orm\OrmFactory;

$cache->delete(OrmFactory::CACHE_ORM_KEY);
```

`$cache->clear()` also removes the entry, together with everything else in the cache store.

> ⚠️ **Warning**: Integrate cache invalidation into your deployment pipeline, right after database migrations.

### Running processes after a schema change

Invalidating the PSR-16 entry does not change an ORM that is already running. Each ORM keeps the schema container it
received when it was created, with or without a persistent cache. A process that started before a migration continues
with the previous schema:

```php
// The ORM was created before this migration
$connection->execute('ALTER TABLE account ADD COLUMN closed_at DATETIME NULL');
$connection->execute('UPDATE account SET closed_at = CURRENT_TIMESTAMP WHERE id = 1');

$account = Account::find(1);
$account->closed_at; // null on a classic entity: the ORM does not know the column
```

No error is reported on a classic entity. The ORM does not read the new column, so the property keeps its default
value, and `save()` does not write the property. On a `MagicEntity`, reading `$account->closed_at` throws an
`OrmException`. `$account->refresh()` and `$cache->clear()` do not change these results.

Apply schema changes in this order:

1. Run the migrations before you create the ORM that the entities use.
2. Delete the `OrmFactory::CACHE_ORM_KEY` entry, if you use a persistent cache.
3. Restart the long-running processes (queue workers, daemons, application servers that keep PHP in memory). They
   read the new schema when they create their ORM.

In a test suite that changes the schema inside one process, create a new ORM after the change. Only one ORM can exist
at a time: reset the current one first, or the constructor throws an `OrmException` (`ORM already initialized`).
Since **1.7**, the entity reflection data follows the new ORM.

```php
use Hector\Orm\Orm;
use Hector\Orm\OrmFactory;

$cache->delete(OrmFactory::CACHE_ORM_KEY);

Orm::$instance = null;
$orm = OrmFactory::orm(
    options: [...],
    connection: $connection,
    cache: $cache,
);
```

---

## Using in-memory cache explicitly

If you want to disable persistent caching entirely (useful for testing), pass no cache:

```php
use Hector\Orm\OrmFactory;

$orm = OrmFactory::orm(
    options: [...],
    connection: $connection,
    cache: null,
);
```

The schema is read from the database when the ORM is created. It lives in memory for the duration of the process and
is not persisted.
