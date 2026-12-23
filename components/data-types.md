---
breadcrumb:
- Components
- Data Types
summary-order: ;3
keywords:
  - types
  - casting
  - datetime
  - json
  - enum
  - uuid
  - boolean
---

# 🎯 Data Types

> ℹ️ **Note**: While the Data Types component is part of the **Hector ORM** ecosystem, it is available as a standalone
> package: [`hectororm/data-types`](https://github.com/hectororm/data-types).
> You can find it on [Packagist](https://packagist.org/packages/hectororm/data-types).
> You can use it independently of the ORM, in any PHP application. 🎉

Data types allow automatic conversion between database values and PHP objects or primitives. This abstraction
facilitates cleaner entity code and ensures consistent handling of complex or custom types, such as enums, UUIDs, or
JSON structures.

Each type supports **bidirectional conversion**:

* From **database → PHP**: during hydration
* From **PHP → database**: during insertion/update

---

## Overview

| Type             | Description                              | Key Arguments                 |
|------------------|------------------------------------------|-------------------------------|
| `BooleanType`    | Integer to PHP boolean                   | –                             |
| `DateTimeType`   | Date string to `DateTimeInterface`       | `format`, `class`, `timezone` |
| `DecimalType`    | Exact `DECIMAL`/`NUMERIC` (no float)     | –                             |
| `EnumType`       | DB value to PHP `enum`                   | `enum`, `try`                 |
| `JsonType`       | JSON string to array/stdClass/scalar     | `associative`                 |
| `NumericType`    | DB number to PHP int/float               | `type`                        |
| `SetType`        | Comma-separated values to array          | –                             |
| `StringType`     | String with optional truncation/encoding | `maxlength`, `encoding`       |
| `UuidType`       | UUID as string                           | `storage`                     |
| `RamseyUuidType` | UUID as `Ramsey\Uuid\UuidInterface`      | `storage`                     |

---

## Built-in types

### BooleanType

`#[Orm\Type(column: 'is_active', type: BooleanType::class)]`

Converts `0`/`1` values from the database to PHP booleans and vice versa.

*No arguments.*

#### Conversion

| Database value | PHP value |
|----------------|-----------|
| `0`            | `false`   |
| `1`            | `true`    |

### DateTimeType

`#[Orm\Type(column: 'created_at', type: DateTimeType::class, format: 'Y-m-d H:i:s', class: DateTimeImmutable::class)]`

Converts formatted date/time strings to `DateTimeInterface` instances and back.

#### Arguments

| Name     | Description                            | Required | Default           |
|----------|----------------------------------------|----------|-------------------|
| format   | Format of datetime string              | No       | `'Y-m-d H:i:s'`   |
| class    | `DateTimeInterface`-implementing class | No       | `DateTime::class` |
| timezone | `DateTimeZone` of returned objects and default for storage | No | `null` |

> 🆕 **Info**: *Since version 1.4*
>
> The `timezone` argument defaults to the PHP timezone (`date_default_timezone_get()`). When writing a Unix
> timestamp, the type formats it in the storage timezone, just as it does for a date object.

> 🆕 **Info**: *Since version 1.5*
>
> When writing to the database (`toSchema()`), date objects and strings carrying an explicit timezone or offset are
> converted to the storage timezone, like numeric timestamps. Strings without a
> timezone are interpreted in that timezone. Fractional seconds are kept according to `format`, and the caller's date
> object is not modified.
>
> ```php
> $type = new DateTimeType(timezone: new DateTimeZone('UTC'));
>
> $type->toSchema(new DateTimeImmutable('2025-07-04 11:00:00', new DateTimeZone('Europe/Paris')));
> // '2025-07-04 09:00:00'
>
> $type->toSchema('2025-07-04T11:00:00+02:00');
> // '2025-07-04 09:00:00'
> ```

#### Storage and object timezones

Since **1.7**, the ORM uses the [connection timezone](connection.md#datetime-parameters) to write and read
date/time values stored without an offset. Each entity follows its own connection, even with a shared `TypeSet`.
If the connection has no timezone, `DateTimeType` uses its own timezone for storage as well as for returned objects.

| Connection `timezone` | Type `timezone` | Stored in | Objects returned in |
|-----------------------|-----------------|-----------|---------------------|
| `null` | `null` | PHP default | PHP default |
| `null` | `Europe/Paris` | `Europe/Paris` | `Europe/Paris` |
| `UTC` | `null` | `UTC` | PHP default |
| `UTC` | `Europe/Paris` | `UTC` | `Europe/Paris` |

For example, with the last configuration, `13:00` in Paris on January 15 is stored as `12:00` UTC and read
back as `13:00` in Paris. The ORM skips this conversion for SQL `DATE` columns: a calendar date must not move
to the previous or next day.

Types implementing `StorageTimezoneAwareInterface` receive the storage timezone through `withStorageTimezone()`,
which returns a new type and leaves the original unchanged.

> **Compatibility:** When reading a stored date into an `int` property, `fromSchema()` now interprets it in
> the storage timezone before returning a Unix timestamp. Previously it used PHP's default timezone even when
> the type specified a different one. This fix also applies to standalone `DateTimeType` instances.

#### Conversion

| Database value          | PHP value                                  |
|-------------------------|--------------------------------------------|
| `'2025-07-04 09:00:00'` | `DateTimeImmutable('2025-07-04 09:00:00')` |
| `'invalid-date'`        | `Exception`                                |

### DecimalType

> 🆕 **Info**: *Since version 1.4*

`#[Orm\Type(column: 'amount', type: DecimalType::class)]`

Keeps `DECIMAL`/`NUMERIC` columns exact. These are arbitrary-precision numbers, so casting them to a PHP
`float` would lose precision (e.g. monetary amounts). This type never goes through `float`: values are kept
as their canonical numeric **string**. When the entity property is typed as `\BcMath\Number` (PHP 8.4+), the
value is hydrated as a `Number` so exact decimal arithmetic is possible.

*No arguments.*

> ℹ️ **Note**: `TypeSet` maps `decimal` and `numeric` columns to `DecimalType` automatically. `float`/`double`
> columns still use `NumericType`.

> ⚠️ **Warning**: A non-numeric value throws a `ValueException` rather than being silently coerced.

#### Conversion

| Database value | PHP value (untyped / `string`) | PHP value (`\BcMath\Number`, PHP 8.4+) |
|----------------|--------------------------------|----------------------------------------|
| `'19.99'`      | `'19.99'`                      | `Number('19.99')`                      |
| `'1.50'`       | `'1.50'`                       | `Number('1.50')`                       |
| `'abc'`        | `ValueException`               | `ValueException`                       |

### EnumType

`#[Orm\Type(column: 'status', type: EnumType::class, enum: Status::class, try: true)]`

Maps string or integer values from the database to backed PHP enums.

> ⚠️ **Warning**: Requires PHP 8.1+ and
> a [backed enum](https://www.php.net/manual/en/language.enumerations.backed.php) (with `string` or `int` backing type).

#### Arguments

| Name | Description                         | Required | Default |
|------|-------------------------------------|----------|---------|
| enum | Backed enum class name              | Yes      | –       |
| try  | Use `tryFrom()` instead of `from()` | No       | `false` |

> 💡 **Tip**: Use `VARCHAR`, `TEXT`, or `INT` columns depending on your enum backing type

> ⚠️ **Warning**: With `try = false`, invalid DB values will throw a `ValueError`

#### Conversion

| Database value | PHP value       | `try = false` behavior | `try = true` behavior |
|----------------|-----------------|------------------------|-----------------------|
| `'draft'`      | `Status::DRAFT` | OK                     | OK                    |
| `'invalid'`    | Exception       | `ValueError`           | `null`                |

### JsonType

`#[Orm\Type(column: 'meta', type: JsonType::class, associative: true)]`

Converts JSON strings into PHP arrays, objects (`stdClass`), or scalars.

#### Arguments

| Name        | Description                                  | Required | Default |
|-------------|----------------------------------------------|----------|---------|
| associative | Decode as array (`true`) or object (`false`) | No       | `true`  |

#### Conversion

| Database JSON     | `associative = true` | `associative = false`      |
|-------------------|----------------------|----------------------------|
| `"hello"`         | `'hello'`            | `'hello'`                  |
| `'123'`           | `123`                | `123`                      |
| `'null'`          | `null`               | `null`                     |
| `'[1,2,3]'`       | `[1,2,3]`            | `[1,2,3]`                  |
| `'{"foo":"bar"}'` | `['foo' => 'bar']`   | `(object)['foo' => 'bar']` |

#### JSON in text columns

Without attribute, the ORM selects a type from the column type in the schema. It does not use the PHP type of the
property and it does not inspect the stored values. An `array` property therefore does not select `JsonType`:

| Column type in the schema                         | Type without attribute | `#[Orm\Type]` attribute |
|---------------------------------------------------|------------------------|-------------------------|
| `JSON` on MySQL, or declared as `JSON` on SQLite  | `JsonType`             | Optional                |
| `JSON` on MariaDB (an alias of `LONGTEXT`)        | `StringType`           | Required                |
| `TEXT`, `VARCHAR` and the other text types        | `StringType`           | Required                |

For JSON stored in a text column, declare the type on the entity:

```php
use Hector\DataTypes\Type\JsonType;
use Hector\Orm\Attributes as Orm;
use Hector\Orm\Entity\Entity;

// invoice.metadata is a TEXT column that contains {"po":"PO-77"}
#[Orm\Type(column: 'metadata', type: JsonType::class)]
class Invoice extends Entity
{
    public ?int $id = null;
    public ?array $metadata = null;
}

Invoice::find(1)->metadata; // ['po' => 'PO-77']
```

> ⚠️ **Warning**: Without the attribute, hydration does not fail. `StringType` casts the raw string to the `array`
> property, which receives `['{"po":"PO-77"}']`: one element that contains the JSON text. `isAltered()` then throws a
> `MapperException` (`Unable to collect entity`). On a `MagicEntity`, the property is the raw JSON string.

With `JsonType`, a value that is not valid JSON throws a `MapperException` when the entity is hydrated.

### NumericType

`#[Orm\Type(column: 'price', type: NumericType::class, numericType: 'float')]`

Casts numeric string values from the database into PHP `int` or `float`.

#### Arguments

| Name        | Description     | Required | Default |
|-------------|-----------------|----------|---------|
| numericType | Target PHP type | No       | `'int'` |

#### Conversion

| Database value | `numericType = 'int'` | `numericType = 'float'` |
|----------------|-----------------------|-------------------------|
| `'42'`         | `42`                  | `42.0`                  |
| `'3.14'`       | `3`                   | `3.14`                  |
| `'abc'`        | `ValueException`      | `ValueException`        |

> 🆕 **Info**: *Since version 1.4*
>
> A non-numeric string (e.g. `'abc'`) now throws a `ValueException` instead of being silently coerced to
> `0`/`0.0`. The legitimate `float` to `int` truncation (e.g. `'3.14'` → `3`) is unchanged.

> 💡 **Tip**: For exact `DECIMAL`/`NUMERIC` values (e.g. monetary amounts), prefer
> [`DecimalType`](#decimaltype), which never goes through a lossy `float`.

### SetType

`#[Orm\Type(column: 'tags', type: SetType::class)]`

Converts comma-separated strings into PHP arrays.

*No arguments.*

#### Conversion

| Database value      | PHP value          |
|---------------------|--------------------|
| `'php,mysql'`       | `['php', 'mysql']` |
| `''` (empty string) | `[]`               |

### StringType

`#[Orm\Type(column: 'title', type: StringType::class, maxlength: 255, encoding: 'UTF-8')]`

Converts database text fields to PHP strings, with optional truncation or encoding.

#### Arguments

| Name      | Description                     | Required | Default |
|-----------|---------------------------------|----------|---------|
| maxlength | Max length for truncation       | No       | `null`  |
| encoding  | Encoding used during truncation | No       | `null`  |

#### Conversion

| Database value    | `maxlength = 5` | PHP value |
|-------------------|-----------------|-----------|
| `'abcdef'`        | `'abcde'`       | `'abcde'` |
| `'✓✓✓✓✓'` (UTF-8) | `'✓✓✓✓✓'`       | `'✓✓✓✓✓'` |

### UuidType

`#[Orm\Type(column: 'uuid', type: UuidType::class, storage: 'binary')]`

Converts UUIDs from and to PHP strings.

#### Arguments

| Name    | Description                   | Required | Default    |
|---------|-------------------------------|----------|------------|
| storage | Format in DB (`binary`, etc.) | No       | `'string'` |

#### Storage guide

| Storage       | Column type  | Length | Notes                      |
|---------------|--------------|--------|----------------------------|
| `binary`      | `BINARY(16)` | 16     | Compact, non-readable      |
| `string`      | `CHAR(36)`   | 36     | RFC 4122 with hyphens      |
| `hexadecimal` | `CHAR(32)`   | 32     | No hyphens, hex characters |

#### Conversion

| Storage       | Database value                           | PHP string UUID                          |
|---------------|------------------------------------------|------------------------------------------|
| `binary`      | `\xB4...` (16 bytes)                     | `'b40c5c6a-e2a4-4b5c-990b-5feacdbdbe68'` |
| `string`      | `'b40c5c6a-e2a4-4b5c-990b-5feacdbdbe68'` | `'b40c5c6a-e2a4-4b5c-990b-5feacdbdbe68'` |
| `hexadecimal` | `'b40c5c6ae2a44b5c990b5feacdbdbe68'`     | `'b40c5c6a-e2a4-4b5c-990b-5feacdbdbe68'` |

### RamseyUuidType

`#[Orm\Type(column: 'uuid', type: RamseyUuidType::class, storage: 'hexadecimal')]`

Converts UUIDs from and to `Ramsey\Uuid\UuidInterface` instances.

> ⚠️ **Warning**: Requires the [`ramsey/uuid`](https://github.com/ramsey/uuid) package.

#### Arguments

| Name    | Description                   | Required | Default    |
|---------|-------------------------------|----------|------------|
| storage | Format in DB (`binary`, etc.) | No       | `'string'` |

#### Storage guide

(see UuidType)

#### Conversion

| DB (hexadecimal)                     | PHP value               |
|--------------------------------------|-------------------------|
| `'b40c5c6ae2a44b5c990b5feacdbdbe68'` | `Uuid::fromString(...)` |

---

## Custom type

Define your own data type by implementing `Hector\DataTypes\Type\TypeInterface`, or extending
`Hector\DataTypes\Type\AbstractType`.

`#[Orm\Type(column: 'foo_column', type: FooType::class, prefix: 'bar_')]`

#### Arguments

| Name   | Description                                     | Required | Default |
|--------|-------------------------------------------------|----------|---------|
| column | Name of the database column                     | Yes      | –       |
| type   | Type class implementing the logic               | Yes      | –       |
| ...    | Additional arguments passed to type constructor | No       | –       |

#### Example implementation

```php
class Foo {
    public function __construct(private string $foo) {}
    public function getValue(): string { return $this->foo; }
}
```

```php
use Hector\DataTypes\Type\AbstractType;
use Hector\DataTypes\ExpectedType;

class FooType extends AbstractType {
    public function __construct(private string $prefix = '') {}

    public function fromSchema(mixed $value, ?ExpectedType $expected = null): mixed {
        return new Foo($this->prefix . $value);
    }

    public function toSchema(mixed $value, ?ExpectedType $expected = null): mixed {
        $raw = $value->getValue();
        // Remove prefix if present
        if (str_starts_with($raw, $this->prefix)) {
            $raw = substr($raw, strlen($this->prefix));
        }
        return $raw;
    }
}
```

Usage:

```php
use Hector\Orm\Attributes as Orm;
use Hector\Orm\Entity\Entity;

#[Orm\Type(column: 'code', type: FooType::class, prefix: 'CODE_')]
class Product extends Entity {
    public Foo $code;
}
```

#### Type of a database column type

Without attribute, the ORM picks the type of a column from its `TypeSet`, by the name of the column type in the
database. Declare a type there to apply it to every column of that type:

```php
use Hector\Orm\Orm;

$types = Orm::get()->getTypes();
$types->add('geometry', new GeometryType());

$types->has('geometry'); // true
```

| Method                                     | Description                                                       |
|--------------------------------------------|-------------------------------------------------------------------|
| `add(string $type, TypeInterface $object)` | Declare, or replace, the type of a database column type           |
| `has(string $type): bool`                  | Whether a type is declared (since 1.7)                            |
| `get(string $type): TypeInterface`         | Get a declared type; throws an `UnexpectedValueException` if none |

A `#[Orm\Type]` attribute takes precedence over the `TypeSet`. A column whose type is not declared is handled as a
string (`StringType`).

The `TypeSet` knows the column type only, not the content of the column. See
[JSON in text columns](#json-in-text-columns) for a text column that stores JSON.

---

## Global best practices

* ✅ Always match DB column names to declared types.
* ✅ Validate that your database contains values compatible with the declared type.
* ⚠️ Attribute must be declared at the **class level**, not on properties.

---

## Installation

```bash
composer require hectororm/data-types
```
