---
breadcrumb:
  - ORM
  - Advanced configuration
summary-order: 2;1
keywords:
  - configuration
  - attributes
  - table
  - type
  - mapper
  - hidden
---

# ⚙️ Advanced configuration

**Hector ORM** allows you to configure advanced entity behaviors using PHP attributes. These attributes can be applied
to your entity classes to control relationships, column visibility, table mapping, type casting, and other behaviors.

## OrmFactory options

When initializing the ORM via `OrmFactory::orm()`, you can pass the following options:

| Option            | Type                   | Required | Description                                                 |
|-------------------|------------------------|----------|-------------------------------------------------------------|
| `schemas`         | `array`                | Yes      | List of database schema names to introspect                 |
| `aliases`         | `array`                | No       | Map of schema names to aliases (e.g., for multi-tenant)     |
| `dsn`             | `string`               | No*      | DSN string (required if no connection provided)             |
| `username`        | `string`               | No       | Database username                                           |
| `password`        | `string`               | No       | Database password                                           |
| `read_dsn`        | `string`               | No       | DSN for read-only replica                                   |
| `name`            | `string`               | No       | Connection name (default: `'default'`)                      |
| `log`             | `bool`                 | No       | Enable query logging (default: `false`)                     |
| `options`         | `array`                | No       | Driver-specific PDO options (since 1.5)                     |
| `datetime_format` | `string`               | No       | Format of the bound date/time values (since 1.7)            |
| `timezone`        | `string\|DateTimeZone` | No       | Database storage timezone, name or object (since 1.7)       |

> 🆕 **Info**: *Since version 1.5* — `options` is forwarded to the created `Connection` as its PDO options. See
> [PDO options](../components/connection.md#pdo-options).

> 🆕 **Info**: *Since version 1.7* — `datetime_format` and `timezone` are forwarded to the created `Connection` to
> convert the [date/time values bound to queries](../components/connection.md#datetime-parameters).
> A non-null `timezone` also sets the [session timezone](../components/connection.md#session-timezone)
> on supported drivers and the [entity storage timezone](../components/data-types.md#storage-and-object-timezones).
> An invalid timezone name throws an `OrmException`.

**Example with all options:**

```php
use Hector\Orm\OrmFactory;

$orm = OrmFactory::orm(
    options: [
        'dsn' => 'mysql:host=localhost;dbname=myapp',
        'username' => 'root',
        'password' => 'secret',
        'read_dsn' => 'mysql:host=replica;dbname=myapp',
        'name' => 'default',
        'log' => true,
        'options' => [PDO::ATTR_TIMEOUT => 5],
        'datetime_format' => 'Y-m-d H:i:s',
        'timezone' => 'UTC',
        'schemas' => ['myapp'],
        'aliases' => [
            'myapp' => 'app', // Use 'app' as alias for 'myapp' schema
        ],
    ],
    connection: null, // Created from options
);
```

**Example with existing connection:**

```php
use Hector\Connection\Connection;
use Hector\Orm\OrmFactory;

$connection = new Connection('mysql:host=localhost;dbname=myapp', 'root', 'secret');

$orm = OrmFactory::orm(
    options: [
        'schemas' => ['myapp'],
    ],
    connection: $connection,
);
```

---

## Relationships

See the [Relationships](relationships.md) section for how to declare `OneToOne`, `OneToMany`, `ManyToOne`, and
`ManyToMany` associations using dedicated attributes.

## Specify column types

Use the `Hector\Orm\Attributes\Type` attribute on the class to define the type of a column and pass optional arguments.
The `type` must implement `TypeInterface`.

See the [Column Types](../components/data-types.md) section for full details and examples.

---

### Example

```php
use Hector\Orm\Attributes as Orm;
use Hector\Orm\Entity\Entity;
use App\Orm\Type\PriceType;

#[Orm\Type(column: 'price', type: PriceType::class, currency: 'EUR')]
class Product extends Entity {
    public float $price;
}
```

Arguments after the type class are passed to the type constructor:

```php
// PriceType receives 'EUR' as first constructor argument
class PriceType extends AbstractType {
    public function __construct(private string $currency = 'USD') {}
    
    // ...
}
```

---

## Hide columns from output

Use the `Hector\Orm\Attributes\Hidden` attribute on the class to remove specific columns from the JSON and debug output
of a `MagicEntity`. This attribute is repeatable.

> ⚠️ **Warning**: `#[Hidden]` is an output filter, not an access control rule. The column is still loaded and saved,
> and your code can still read and write it.

### On a `MagicEntity`

```php
use Hector\Orm\Attributes as Orm;
use Hector\Orm\Entity\MagicEntity;

#[Orm\Hidden('password')]
#[Orm\Hidden('token')]
class User extends MagicEntity {
}
```

Since **1.4**, the attribute filters these outputs only:

| Operation                                   | Hidden column           |
|---------------------------------------------|-------------------------|
| `json_encode($user)`, `jsonSerialize()`     | Omitted                 |
| `var_dump($user)`, `print_r($user)`         | Omitted                 |
| `json_encode()` on a collection of users    | Omitted for each entity |
| `$user->password`, `isset($user->password)` | Available               |
| `$user->password = '...'`, then `save()`    | Written                 |
| `serialize($user)`, `var_export($user)`     | Included                |

```php
$user = User::find(1);

json_encode($user); // {"id":1,"email":"john@example.com"}
$user->password;    // The stored value
```

### On a classic `Entity`

A classic entity does not implement `JsonSerializable`, so `#[Hidden]` does not change `json_encode()`. PHP encodes
every public property, including a hidden column:

```php
use Hector\Orm\Attributes as Orm;
use Hector\Orm\Entity\Entity;

#[Orm\Hidden('password')]
class User extends Entity
{
    public ?int $id = null;
    public ?string $email = null;
    public ?string $password = null;
}

json_encode(User::find(1)); // {"id":1,"email":"john@example.com","password":"..."}
```

Select the fields of a response explicitly instead of encoding the entity:

```php
$user = User::find(1);

json_encode(['id' => $user->id, 'email' => $user->email]);
```

A `protected` or `private` property is not encoded by `json_encode()`, with or without the attribute. `var_dump()` and
`print_r()` show no property of a classic entity.

---

## Define a primary column

Use the `Hector\Orm\Attributes\Primary` attribute on the class to designate one or more columns as the primary key.

This attribute is only necessary when the schema does not already declare the primary key, such as:

- Database views (no intrinsic primary key)
- Tables without explicit `PRIMARY KEY` constraint
- Legacy databases with incomplete schema

**Example with a view:**

```php
use Hector\Orm\Attributes as Orm;
use Hector\Orm\Entity\MagicEntity;

#[Orm\Table('user_summary_view')]
#[Orm\Primary('user_id')]
class UserSummary extends MagicEntity {}
```

**Example with composite primary key:**

```php
use Hector\Orm\Attributes as Orm;
use Hector\Orm\Entity\MagicEntity;

#[Orm\Primary('order_id', 'product_id')]
class OrderLine extends MagicEntity {}
```

---

## Enable optimistic locking

> 🆕 **Info**: *Since version 1.7*

Use the `Hector\Orm\Attributes\Version` attribute on the class to declare an integer version column managed by the
ORM. Updates and deletions are conditioned on the loaded version, and updates increment it.

```php
use Hector\Orm\Attributes as Orm;
use Hector\Orm\Entity\MagicEntity;

#[Orm\Version('version')]
class Article extends MagicEntity {}
```

See [Optimistic locking](optimistic-locking.md).

---

## Set custom table and schema names

By default, the entity class name is used as the table name. If your database table name differs from the entity class
name, or if you're working with multiple schemas/databases, you can override this behavior using the
`Hector\Orm\Attributes\Table` attribute on the class.

You can also specify a schema alias defined in your database configuration during schema generation.

**Example:**

```php
use Hector\Orm\Attributes as Orm;
use Hector\Orm\Entity\MagicEntity;

#[Orm\Table('table_name', 'schema_name')]
class Foo extends MagicEntity {
}
```

In this example:

* The entity `Foo` maps to the table named `table_name`
* The table resides in the database schema `schema_name`

If you're using schema aliases, `schema_name` should match the alias defined in your schema configuration.

The schema name is optional and should be used only when needed, such as in multi-database setups with overlapping table
names.

---

## Default ordering

Use the `Hector\Orm\Attributes\OrderBy` attribute on the class to define a default sort order for queries on this
entity. This attribute is repeatable to support multi-column sorting.

**Example:**

```php
use Hector\Orm\Attributes as Orm;
use Hector\Orm\Entity\MagicEntity;

#[Orm\OrderBy('created_at', 'DESC')]
#[Orm\OrderBy('name', 'ASC')]
class Post extends MagicEntity {}
```

In this example, all queries on `Post` will be sorted by `created_at DESC`, then by `name ASC` by default.

| Parameter | Type   | Required | Description                      |
|-----------|--------|----------|----------------------------------|
| `column`  | string | Yes      | Column name to sort by           |
| `order`   | string | No       | Sort direction (`ASC` or `DESC`) |

> 💡 **Tip**: You can override the default order in any query using `orderBy()` on the builder.

---

## Specify a custom mapper

Use the `Hector\Orm\Attributes\Mapper` attribute on the class to associate a custom mapper. The given class must
implement `MapperInterface`.

**Example:**

```php
use Hector\Orm\Attributes as Orm;
use Hector\Orm\Entity\Entity;

#[Orm\Mapper(CustomUserMapper::class)]
class User extends Entity {
    public int $id;
    public string $email;
}
```

**Custom mapper implementation:**

```php
use Hector\Orm\Mapper\Mapper;
use Hector\Orm\Mapper\MapperInterface;

class CustomUserMapper extends Mapper implements MapperInterface
{
    public function hydrateEntity(object $entity, array $data): void
    {
        // Custom hydration logic
        parent::hydrateEntity($entity, $data);
        
        // Example: normalize email
        if (isset($data['email'])) {
            $entity->email = strtolower(trim($data['email']));
        }
    }
}
```

This allows custom logic to be injected for mapping between the entity and database representation.
