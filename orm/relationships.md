---
breadcrumb:
  - ORM
  - Relationships
summary-order: ;5
keywords:
  - relationships
  - has-one
  - has-many
  - belongs-to
  - many-to-many
  - polymorphic
  - morph-to
  - eager-loading
---

# 🔗 Relationships

This guide presents all relationship types in **Hector ORM** using named parameters, including filtering options,
polymorphic handling, and advanced querying via builders. It also provides contextual explanations to help you
understand when and how to use each feature.

## Overview of attributes

**Hector ORM** provides the following attributes to declare entity relationships. These attributes are declared as PHP attributes
and support named parameters.

| Attribute       | Purpose                                  |
|-----------------|------------------------------------------|
| `HasOne`        | References one entity through a local foreign key |
| `HasOneChild`   | Defines a single child with the foreign key on the target (available since v1.5.0) |
| `HasMany`       | Defines a one-to-many relationship       |
| `BelongsToMany` | Defines a many-to-many link via pivot    |
| `BelongsTo`     | References a scalar parent by reusing an opposite mapping |
| `InverseOf`     | Structurally reverses an explicitly named relationship (available since v1.5.0) |
| `MorphMany`     | Defines the children of a polymorphic relationship (available since v1.7.0) |
| `MorphOne`      | Defines the single child of a polymorphic relationship (available since v1.7.0) |
| `MorphTo`       | References one of several parent types through a discriminator (available since v1.7.0) |
| `MorphToMany`   | Defines a many-to-many link via a pivot shared between several types (available since v1.7.0) |

### Parameters

| Parameter     | Type          | Required | Description                                                   |
|---------------|---------------|----------|---------------------------------------------------------------|
| `target`      | string (FQCN) | Yes      | The target entity class                                       |
| `name`        | string        | Yes      | The public name used to access the relation                   |
| `columns`     | array         | No       | Mapping of current entity column → target column. See [Default columns](#default-columns) |
| `pivotTable`  | string        | No       | Name of the pivot table (for `BelongsToMany` only)            |
| `columnsFrom` | array         | No       | Mapping of current entity column → pivot column (for `BelongsToMany`) |
| `columnsTo`   | array         | No       | Mapping of pivot column → target column (for `BelongsToMany`) |
| `discriminator` | array       | Yes      | Column → value naming the type (polymorphic relationships only, where columns are required too) |

### Additional parameters

These optional named parameters can be used to filter or shape the relationship:

| Parameter | Type            | Description                                   |
|-----------|-----------------|-----------------------------------------------|
| `where`   | array           | Static WHERE conditions on the related entity |
| `orderBy` | string or array | ORDER BY clause                               |
| `groupBy` | string or array | GROUP BY clause                               |
| `having`  | array           | HAVING conditions for grouped queries         |
| `limit`   | int             | Maximum number of results returned            |

---

## One-to-One / Many-to-One

A `HasOne` relationship references one instance of another entity, with the foreign key stored on the **current entity**.
For a single child whose foreign key is stored on the target, use [HasOneChild](#single-child-hasonechild).

### Example: A User has one related Profile entity

```php
use Hector\Orm\Attributes\InverseOf;
use Hector\Orm\Attributes\HasOne;
use Hector\Orm\Attributes\Table;
use Hector\Orm\Entity\MagicEntity;

#[Table('users')]
#[HasOne(
    target: Profile::class,
    name: 'profile',
    columns: ['profile_id' => 'id'],
)]
class User extends MagicEntity {}

#[Table('profiles')]
#[InverseOf(
    target: User::class,
    name: 'users',
    foreignName: 'profile',
)]
class Profile extends MagicEntity {}
```

Here, `users.profile_id` references `profiles.id`. With the existing `HasOne` implementation (`ManyToOne`), the inverse
`$profile->users` is a collection. The child-owned foreign key example below has scalar navigation in both directions.

### With filters

Use filtering parameters directly to restrict results statically (e.g. only active profiles).

```php
#[HasOne(
    target: Profile::class,
    name: 'profile',
    columns: ['profile_id' => 'id'],
    where: ['active' => '1']
)]
```

---

## Single child: HasOneChild

> **Available since v1.5.0:** This API addresses [issue #135](https://github.com/hectororm/hectororm/issues/135).

Use `HasOneChild` when the current entity is the parent and the foreign key belongs to its single child:

```text
users.id ← profiles.user_id (FOREIGN KEY + UNIQUE)
```

```php
use Hector\Orm\Attributes as Orm;
use Hector\Orm\Entity\MagicEntity;

#[Orm\Table('users')]
#[Orm\HasOneChild(
    target: Profile::class,
    name: 'profile',
    columns: ['id' => 'user_id'],
    orphanRemoval: true,
)]
class User extends MagicEntity {}

#[Orm\Table('profiles')]
#[Orm\BelongsTo(
    target: User::class,
    name: 'user',
    foreignName: 'profile',
)]
class Profile extends MagicEntity {}
```

Both `$user->profile` and `$profile->user` return an entity or `null`. On creation:

```php
$user = new User();
$user->name = 'Example';
$user->profile = new Profile();
$user->profile->bio = 'Hello';
$user->save();
```

Hector saves the user, propagates its generated identifier into `profile.user_id`, then saves the profile. A bidirectional
graph may also be saved from the child side. Resolved one-to-one directions participate in lifecycle transactions on
either side; an invalid child write also rolls back a new parent. Deferred batches prioritize materialized parent roots
even when a child was queued first. Existing related non-link field changes still use `save(cascade: true)`.

For the complete sequence from assignment to commit or rollback, see the
[end-to-end lifecycle workflow](relationship-lifecycle.md#end-to-end-workflow).

The relation accepts the target type, its subclasses or `null`; it does not accept a collection. Declare a `UNIQUE`
constraint on the child FK, or use a shared primary key, to enforce at most one child per parent in the database. Multiple
children returned by a parent-side read are rejected rather than silently selecting one.

### Detachment, replacement and filters

`HasOneChild` defaults to `orphanRemoval: false`; declaring a child does not implicitly authorize deleting it.

| Configuration | Assigning `null` or replacing the child |
| --- | --- |
| `orphanRemoval: false` | Detach the old child if all linking columns can be cleared; otherwise throw `RelationException`. |
| `orphanRemoval: true` | Delete the old child before attaching the replacement. |

Replacements are atomic through the shared `Lifecycle` service. Reassigning the same persisted child does not delete it.
A new instance with an assigned/shared primary key is still a new entity requiring an INSERT; replacement must follow the
declared policy. Failed writes restore generated keys, the previous entity state and the pending scalar assignment.

An explicit assignment works even if the previous child was not loaded. Hector resolves that previous child through the
relation view. Query hydration is not an assignment and does not overwrite an already-pending assignment.

`where`, `orderBy`, `limit`, `groupBy` and `having` configure the read view, as with other relationships. A child hidden by
that view is never implicitly deleted. If it already owns the unique FK, attempting to insert another child will fail the
database constraint and roll back. Read filters are not default values for new entities.

`getRelated()->unset('profile')` discards the cache and pending assignment; it does not change the database. Parent deletion
remains governed by SQL FK actions or explicit ORM deletes. See [Relationship lifecycle](relationship-lifecycle.md).

### Advanced direction configuration

For custom mapper declarations, `Relationships::oneToOne()` exposes the direction explicitly:

```php
$relationships->oneToOne(
    target: Profile::class,
    name: 'profile',
    columns: ['id' => 'user_id'],
    isParent: true,
    orphanRemoval: true,
);
```

`isParent` belongs to the existing `Relationship\OneToOne` constructor and the programmatic declaration:

| Value | Meaning |
| --- | --- |
| `true` | Source is the parent; save it before the target child. `HasOneChild` fixes this role. |
| `false` | Source is the child; save the target parent as needed before propagating its keys locally. |
| `null` | Infer a unique matching FK direction from schema metadata; otherwise keep the historical child-side strategy before v2. |

When `columns` is omitted, Hector can infer one FK mapping. Several distinct matching mappings require explicit columns.
Without a matching FK, conventional column names come from the source PK for an explicit parent role, or from the target
PK for the child/historical role. PK membership or column names alone never establish the dependency direction.

The relation exposes `isParent()` (resolved `true`, `false`, or `null` for historical fallback) and
`getConfiguredIsParent()` (the originally supplied option). `reverse()` inverts a resolved direction and the mapping,
but does not copy orphan-removal policies. An unresolved historical relation keeps its historical inverse before v2.

**Compatibility:** `HasOne` still creates `ManyToOne`. Direct users of `OneToOne` may observe corrected write ordering when
the schema reveals a FK on the target, and corrected ordering in its inverse. Specify the direction explicitly when the
schema cannot establish it. Removal of the historical fallback is tracked for v2.

---

## One-to-Many

A `HasMany` relationship allows a single entity to reference multiple target entities. This is typically used for
collections. The foreign key is stored on the **target entity**.

### Example: A User is linked to multiple Posts

```text
user.id ← post.user_id (FOREIGN KEY)
```

```php
#[HasMany(
    target: Post::class,
    name: 'posts',
    columns: ['id' => 'user_id'],
)]
class User extends MagicEntity {}

#[HasOne(
    target: User::class,
    name: 'author',
    columns: ['user_id' => 'id'],
)]
class Post extends MagicEntity {}
```

In `columns`, each key is a column of the entity that declares the relationship, and each value is a column of the
target. `User` declares `['id' => 'user_id']`: `user.id` is compared with `post.user_id`. `Post` declares the opposite
pair for the same foreign key.

### With sorting and limit

```php
#[HasMany(
    target: Post::class,
    name: 'posts',
    columns: ['id' => 'user_id'],
    orderBy: ['created_at' => 'DESC'],
    limit: 5
)]
```

### Default columns

When `columns` is omitted on `HasMany` or `HasOne`, Hector starts from the primary key of the referenced entity: `User`
in both declarations above. It then looks for the column that holds this key on the other entity:

- Since **1.7.1**, Hector reads the foreign keys declared in the schema. A foreign key from `post` to the primary key of
  `user` supplies the mapping, so `posts` resolves to `['id' => 'user_id']` and `author` to `['user_id' => 'id']`.
- When several foreign keys match, such as `message.sender_id` and `message.recipient_id`, Hector keeps the one whose
  columns have the same names as the primary key. Without such a foreign key, it throws a `RelationException` that asks
  for explicit columns.
- Without a matching foreign key, both sides use the names of the primary key columns: `['id' => 'id']` here.

> ⚠️ **Warning**: The same-name default does not fail when both tables have an `id` column. It compares `user.id` with
> `post.id`, so `$user->posts` returns the post whose identifier equals the identifier of the user. This post can belong
> to another user. Version 1.7.0 always applies this default, even when the schema declares a foreign key
> ([issue #243](https://github.com/hectororm/hectororm/issues/243)). Declare `columns` when the schema has no foreign
> key, or when your code must also run on 1.7.0.

This default is not the direction inference of `OneToOne` described in
[Advanced direction configuration](#advanced-direction-configuration). `BelongsToMany` does not read foreign keys: see
[Default pivot](#default-pivot).

---

## Many-to-Many

A `BelongsToMany` relationship is used when an entity is related to many others, and vice versa, through a pivot table.

### Example: A User can be assigned multiple Roles

```text
user.id ← user_role.user_id
role.id ← user_role.role_id
```

```php
#[BelongsToMany(
    target: Role::class,
    name: 'roles',
    pivotTable: 'user_role',
    columnsFrom: ['id' => 'user_id'],
    columnsTo: ['role_id' => 'id'],
)]
class User extends MagicEntity {}
```

Both mappings follow the path from the current entity to the target. `columnsFrom` maps a column of the current entity
to a pivot column: `user.id` to `user_role.user_id`. `columnsTo` maps a pivot column to a column of the target:
`user_role.role_id` to `role.id`.

### With filters and sorting

`where` and `orderBy` apply to the columns of the target entity:

```php
#[BelongsToMany(
    target: Role::class,
    name: 'roles',
    pivotTable: 'user_role',
    columnsFrom: ['id' => 'user_id'],
    columnsTo: ['role_id' => 'id'],
    where: ['enabled' => '1'],
    orderBy: ['name' => 'ASC']
)]
```

### Default pivot

`pivotTable`, `columnsFrom` and `columnsTo` are optional. Hector does not read the foreign keys of the pivot table to
fill them:

- `pivotTable` defaults to the two table names joined by an underscore, the current entity first: `user_role`.
- `columnsFrom` and `columnsTo` default to the primary key columns of each entity. The pivot table must contain columns
  with the same names.

The short declaration below therefore works with the primary keys `user.user_id` and `role.role_id`, and the pivot
columns `user_role.user_id` and `user_role.role_id`:

```php
#[BelongsToMany(
    target: Role::class,
    name: 'roles'
)]
class User extends MagicEntity {}
```

With `user.id` and `role.id`, the same declaration looks for a column `user_role.id` on both sides. Hector throws an
`OrmException` when it loads the relationship. Declare `columnsFrom` and `columnsTo` as in the first example.

---

## Polymorphic relationships

> **Available since v1.7.0:** Introduced by [issue #196](https://github.com/hectororm/hectororm/issues/196) and
> [issue #197](https://github.com/hectororm/hectororm/issues/197).

A polymorphic relationship lets one table reference rows of several other tables through two columns: a key, and a
*discriminator* naming the type of the referenced row.

```text
comments.commentable_type = 'article' → articles.id = comments.commentable_id
comments.commentable_type = 'video'   → videos.id   = comments.commentable_id
```

No foreign key can describe such a reference, so `columns` and `discriminator` are always declared explicitly. The
discriminator stores a value you choose (`'article'`), never a class name: renaming a class does not touch your data.
The value must be a string or an integer; other types, such as booleans and floats, are rejected when the relationship is
declared.

### Parent side: MorphMany and MorphOne

```php
use Hector\Orm\Attributes as Orm;
use Hector\Orm\Entity\MagicEntity;

#[Orm\MorphMany(
    target: Comment::class,
    name: 'comments',
    columns: ['id' => 'commentable_id'],
    discriminator: ['commentable_type' => 'article'],
)]
class Article extends MagicEntity {}

#[Orm\MorphMany(
    target: Comment::class,
    name: 'comments',
    columns: ['id' => 'commentable_id'],
    discriminator: ['commentable_type' => 'video'],
)]
class Video extends MagicEntity {}
```

`MorphOne` takes the same parameters and returns a single child or `null`, like [`HasOneChild`](#single-child-hasonechild).

The discriminator is part of the relationship, not a read filter:

- **Reading**: `$article->comments` only returns comments whose type is `article`, including when an article and a video
  share the same identifier. Eager loading and [conditions through the relationship](builder.md#filtering-through-relationships)
  apply it too.
- **Writing**: a child added to the relationship receives the parent key **and** the discriminator.

```php
$comment = new Comment();
$comment->body = 'Nice article!';

$article->comments[] = $comment;
$article->save();

// comments.commentable_type = 'article', comments.commentable_id = <article id>
```

Both attributes default to `orphanRemoval: false`: removing a child clears its key and keeps its discriminator. Use
`orphanRemoval: true` to delete removed children, which is required when the key column is not nullable. See
[Relationship lifecycle](relationship-lifecycle.md).

### Child side: MorphTo

`MorphTo` is repeatable: declare one line per parent type. Lines sharing the same `name` form one relationship resolving
to the parent named by the discriminator of the row.

```php
#[Orm\MorphTo(
    target: Article::class,
    name: 'commentable',
    columns: ['commentable_id' => 'id'],
    discriminator: ['commentable_type' => 'article'],
)]
#[Orm\MorphTo(
    target: Video::class,
    name: 'commentable',
    columns: ['commentable_id' => 'id'],
    discriminator: ['commentable_type' => 'video'],
)]
class Comment extends MagicEntity {}

$comment->commentable; // Article, Video or null
```

A line with its own `name` is a relationship limited to one parent type:

```php
#[Orm\MorphTo(
    target: Article::class,
    name: 'article',
    columns: ['commentable_id' => 'id'],
    discriminator: ['commentable_type' => 'article'],
)]
#[Orm\MorphTo(
    target: Video::class,
    name: 'video',
    columns: ['commentable_id' => 'id'],
    discriminator: ['commentable_type' => 'video'],
)]
class Comment extends MagicEntity {}

$comment->article; // Article, or null when the comment belongs to a video
$comment->video;   // Video, or null when the comment belongs to an article
```

Both forms may be declared on the same entity.

| Operation | Behavior |
| --- | --- |
| Reading | Resolves to `null` when the discriminator names no parent type of the relationship, or when no row matches the key. A parent is never matched by key alone. |
| Assigning an entity | Writes the key and the discriminator on save. A new parent is saved first. |
| Assigning `null` | Clears the key and keeps the discriminator. Ignored when the row belongs to a parent type outside the relationship. |
| Saving without assignment | A value that was only read is never written back: a reference to a deleted parent survives a save. |
| Eager loading | One query per parent type present in the result. |

```php
$comment->commentable = $video;
$comment->save();

// comments.commentable_type = 'video', comments.commentable_id = <video id>
```

Relationships sharing the same columns stay consistent: assigning one drops the cached value of the others, and the
last assignment wins. Until the entity is saved, the others are read again from the columns of the entity, which still
hold their previous values.

Nested eager loading works on a result mixing several classes. A nested relationship missing on some of them is skipped
for these classes; it must exist on at least one.

```php
$comments = Comment::query()->with(['commentable' => ['author']])->all();
```

> ⚠️ **Constraints**
>
> - Lines sharing a `name` must use the same source columns and the same discriminator column, each parent type once,
>   each with its own discriminator value. Target columns may differ between parent types.
> - `MorphTo` cannot share its `name` with another kind of relationship.
> - `MorphTo` does not accept `where`, `orderBy`, `groupBy`, `having` or `limit`.
> - A condition through a relationship with several parent types (`where('commentable.title', ...)`) is rejected: the
>   table to join depends on each row. Use a relationship with its own name instead (`where('article.title', ...)`).
> - `BelongsTo` and `InverseOf` cannot invert `MorphMany`, `MorphOne` or `MorphTo`: declare both sides explicitly.

### Many-to-many: MorphToMany

> Introduced by [issue #200](https://github.com/hectororm/hectororm/issues/200).

A polymorphic many-to-many relationship goes through a pivot table shared between several types, whose rows carry the
discriminator:

```text
taggables: tag_id, taggable_type, taggable_id

taggable_type = 'article' → articles.id = taggable_id
taggable_type = 'video'   → videos.id   = taggable_id
```

`MorphToMany` declares both sides. The pivot table, its columns and the discriminator are always explicit:

```php
#[Orm\MorphToMany(
    target: Tag::class,
    name: 'tags',
    pivotTable: 'taggables',
    columnsFrom: ['id' => 'taggable_id'],
    columnsTo: ['tag_id' => 'id'],
    discriminator: ['taggable_type' => 'article'],
)]
class Article extends MagicEntity {}

#[Orm\MorphToMany(
    target: Article::class,
    name: 'articles',
    pivotTable: 'taggables',
    columnsFrom: ['id' => 'tag_id'],
    columnsTo: ['taggable_id' => 'id'],
    discriminator: ['taggable_type' => 'article'],
)]
class Tag extends MagicEntity {}
```

Each relationship has a single target: on the `Tag` side, declare one relationship per type (`articles`, `videos`),
each with its own discriminator value.

The discriminator applies to the pivot table:

- **Reading**: `$article->tags` only follows the pivot rows of type `article`, including when an article and a video
  share the same identifier. Eager loading and [conditions through the relationship](builder.md#filtering-through-relationships)
  apply it too.
- **Writing**: attaching an entity inserts the pivot row with the discriminator. Detaching an entity, or updating
  [additional pivot data](#pivot-data-many-to-many), only affects the pivot row of that type.
- **Additional pivot data** cannot override either foreign key or the discriminator. On save, only exact names of
  other pivot columns are accepted. Unknown names and numeric assignment tuples are ignored. A tag loaded through
  `$video->tags` can therefore be attached to an article without carrying the video's type over.

```php
$article->tags[] = $tag;
$article->save();

// taggables: tag_id = <tag id>, taggable_type = 'article', taggable_id = <article id>
```

The opposite side may be derived with [`InverseOf`](#structural-inversion-inverseof): the inverse uses the same pivot
discriminator.

```php
#[Orm\InverseOf(target: Article::class, name: 'articles', foreignName: 'tags')]
class Tag extends MagicEntity {}
```

`where`, `orderBy` and the other filtering parameters are accepted and apply to the target entity, as with
`BelongsToMany`.

> 💡 **Tip**: Include the discriminator in the unique key of the pivot table, e.g.
> `UNIQUE (tag_id, taggable_type, taggable_id)`.

### Programmatic declaration

```php
$relationships->morphMany(Comment::class, 'comments', ['id' => 'commentable_id'], ['commentable_type' => 'article']);
$relationships->morphOne(Image::class, 'image', ['id' => 'imageable_id'], ['imageable_type' => 'article']);

// Call morphTo() once per parent type; the same name extends the same relationship
$relationships->morphTo(Article::class, 'commentable', ['commentable_id' => 'id'], ['commentable_type' => 'article']);
$relationships->morphTo(Video::class, 'commentable', ['commentable_id' => 'id'], ['commentable_type' => 'video']);

$relationships->morphToMany(
    Tag::class,
    'tags',
    'taggables',
    ['id' => 'taggable_id'],
    ['tag_id' => 'id'],
    ['taggable_type' => 'article'],
);
```

### Filtered relationships are not polymorphic relationships

Before v1.7.0, this guide suggested emulating polymorphism with regular relationships filtered by
`where: ['commentable_type' => '...']`. A `where` is only a read filter on the **target** table, so this approach is
discouraged:

- a child added to a filtered `HasMany` does not receive the discriminator;
- a condition through the relationship joins without the filter;
- on the child side, the filter applies to the parent table, which has no discriminator column.

---

## Structural inversion: InverseOf

> **Available since v1.5.0:** Introduced by [issue #145](https://github.com/hectororm/hectororm/issues/145).

Use `InverseOf` for generic structural inversion. `target`, `name`, and `foreignName` are all required:

```php
#[Orm\HasOne(target: User::class, name: 'author', columns: ['author_id' => 'id'])]
class Article extends MagicEntity {}

#[Orm\InverseOf(
    target: Article::class,
    name: 'articles',
    foreignName: 'author',
    where: ['published' => true],
    orderBy: ['created_at' => 'DESC'],
)]
class User extends MagicEntity {}
```

The programmatic equivalent returns a configurable relationship immediately:

```php
$relationships->inverseOf(Article::class, 'articles', 'author')
    ->whereEquals(['published' => true])
    ->orderBy('created_at', 'DESC');
```

| Referenced relationship | Structural inverse |
| --- | --- |
| `ManyToOne` (`HasOne`) | `OneToMany` |
| `OneToMany` (`HasMany`) | `ManyToOne` |
| `OneToOne` | `OneToOne`, with resolved parent/child direction reversed |
| `ManyToMany` | `ManyToMany`, with pivot mappings reversed |

Entity endpoints and column mappings are swapped. Custom relationships are supported when `reverse($name)` returns
a distinct, valid structural inverse with the requested name and swapped endpoints. Custom implementations are responsible
for their cardinality, persistence direction, mappings and non-inheritance of destructive lifecycle policies.

### Independent query views

`where`, `orderBy`, `limit`, `groupBy` and `having` from the original declaration are not copied. Options on `InverseOf`
apply to its own target. An inversion is not the set-theoretic inverse of a filtered or top-N query. Filters do not assign
values to newly saved entities: set fields such as `published` explicitly.

Existing eager-loading limit semantics remain: a limit on a batched related query does not promise top-N results per parent.
Loading a collection does not prefill an opposite filtered relation in a way that bypasses its own query options.

### Lifecycle and migration from BelongsTo

`BelongsTo` remains supported without deprecation for scalar child-to-parent references, including the inverse of
`HasMany` and `HasOneChild`. Its optional `foreignName` still reuses the named parent mapping.

Collection-valued inversions and resolved parent-side `OneToOne` inversions now emit `E_USER_DEPRECATED` once per
registry/relation name, while retaining their behavior before v2. Scalar cardinality alone does not establish a parent
reference. An unresolved historical `OneToOne` direction retains its compatibility fallback without this deprecation;
configure its direction explicitly to remove the uncertainty. Custom relation types with no recognized role are not
classified solely from their name. Major-version enforcement is tracked in
[issue #147](https://github.com/hectororm/hectororm/issues/147).

For generic inversion, migrate:

```php
// Before: collection inversion with the historical detached-child deletion policy.
#[Orm\BelongsTo(target: Article::class, name: 'articles', foreignName: 'author')]

// After: preserve that deletion policy explicitly.
#[Orm\InverseOf(
    target: Article::class,
    name: 'articles',
    foreignName: 'author',
    orphanRemoval: true,
)]
```

If deletion is not intended, omit `orphanRemoval` or set it to `false`: new parent-side inversions detach children by
default and reject detachment when linking columns cannot be cleared. Do not add `orphanRemoval: true` mechanically to
all migrations: it is valid only for supported parent-to-child relations. Parent references and pivot relations reject
explicit unsupported lifecycle options. Pivot detachment deletes links, never the shared target entity.

`InverseOf` does not inherit destructive policies from the referenced declaration. It is also valid to replace a generic
inversion with a concrete relation such as `HasMany` and an explicit mapping.
See [Relationship lifecycle](relationship-lifecycle.md).

---

## Inverse relationship resolution

> **Available since v1.5.0:** The initialization behavior described here was introduced by
> [issue #153](https://github.com/hectororm/hectororm/issues/153).

`InverseOf` derives a relationship by reversing another declaration. Its required `foreignName` selects that declaration on
the target entity. Relationship attributes are discovered before their dependencies are resolved, so an inverse can
appear before its concrete definition, including on the same entity:

```php
use Hector\Orm\Attributes as Orm;
use Hector\Orm\Entity\MagicEntity;

#[Orm\Table('categories')]
#[Orm\InverseOf(target: Category::class, name: 'children', foreignName: 'parent')]
#[Orm\HasOne(target: Category::class, name: 'parent', columns: ['parent_id' => 'id'])]
class Category extends MagicEntity {}
```

Here, `categories.id` is the primary key and nullable `categories.parent_id` references it. `parent` supplies the
concrete mapping; `children` reverses it. Either attribute order works. Dependencies between different entity mappers
and chains of inversions also resolve when they ultimately reach a concrete relationship definition.

### Dependency cycles

A loop consisting only of inversions cannot supply its own mapping. For example, if `User.articles` reverses
`Article.author` and `Article.author` reverses `User.articles`, resolution throws `RelationException` with a path:

```text
Circular relationship dependency: User.articles -> Article.author -> User.articles
```

Messages use fully qualified entity class names. Self-references and bidirectional navigation are valid when a concrete
definition anchors the dependency chain, as in the category example above.

### Lookup and validation timing

The default mapper's `getRelationships()` discovers attributes and returns a registry. Individual relationships are
constructed when requested through `get()` or selected by `getWith()`, including accesses triggered by entity navigation.
Their attribute options and clauses are applied before a resolved relationship becomes accessible from the cache.

- Attribute-constructor errors still occur during discovery. Errors from relationship construction, options, clauses,
  or dependency resolution occur when the affected relationship is resolved, rather than simply when the registry is obtained.
- `exists()` and `count()` include discovered declarations without constructing them. They do not validate the relationships.
- A named `getWith()` lookup checks that the declaration exists and targets the requested entity. As before, a supplied
  name takes precedence over its optional column filter.
- An unnamed lookup considers every declaration targeting the requested entity. Multiple candidates are ambiguous even
  if only one has been constructed. Supply `foreignName` when declaring an inverse with several possible opposite relations.
- Column-filtered lookups resolve candidates as needed to compare their source columns. Already available column metadata
  can exclude an unrelated in-progress relationship without resolving it.
- Failed initialization is not cached as a completed relationship. A later access retries initialization and either succeeds
  or reports the error again. Unrelated relationships can still be resolved independently.

Programmatic declarations remain immediate and configurable:

```php
$relationships->hasMany(Comment::class, 'comments', ['id' => 'article_id'])->orderBy('created_at', 'DESC');
```

Custom relationship attributes continue to use `addRelationship()` and `addClauses()`, and custom mappers can extend
`getRelationships()`. These hooks must account for attribute relationships now being constructed on demand. PHP declarations
inside a mapper or custom hook become available only after that code executes; the resolver does not discover future
programmatic calls. Direct calls to an attribute's `init()` remain immediate.

---

## Accessing relations

After declaration, relationships are directly accessible as properties (if using `MagicEntity`).

```php
$user->profile; // Profile entity
$comment->target; // Either Article or Video instance
```

For collections:

```php
foreach ($user->posts as $post) {
    echo $post->title;
}
```

If you're not using `MagicEntity`, you can expose relationships through explicit methods:

```php
class User extends Entity {
    public function getProfile(): ?Profile
    {
        return $this->getRelated()->get('profile');
    }
    
    public function getPosts(): Collection
    {
        return $this->getRelated()->get('posts');
    }
}
```

---

## Eager loading

Use `with()` to preload relationships and avoid the N+1 query problem.

```php
$users = User::query()->with(['profile', 'posts'])->all();

// Nested eager loading
$users = User::query()->with(['posts' => ['comments', 'author']])->all();
```

> **See also**: You can filter entities through their relationships using dot notation in conditions (e.g.
> `where('relation.column', value)` or `where('relation1.relation2.column', value)`).
> See [Filtering through relationships](builder.md#filtering-through-relationships) in the Builder documentation.

---

## Persisting relations

### Assigning relations

With `MagicEntity`, you can assign relations directly as properties:

```php
$user = User::find(1);

// One-to-One / Many-to-One
$profile = new Profile();
$profile->bio = 'Hello world';
$user->profile = $profile;

// One-to-Many / Many-to-Many (assign collection)
$user->roles = new Collection([$role1, $role2]);
```

With classic `Entity`, use `getRelated()->set()`:

```php
$user->getRelated()->set('profile', $profile);
```

### Saving new relations

When assigning **new** (not yet persisted) entities, the ORM automatically detects they need to be saved:

```php
$user = User::find(1);

$profile = new Profile();
$profile->bio = 'New profile';
$user->profile = $profile;

$user->save(); // Profile is automatically saved (new entity detected)
```

### Saving modified relations

For **existing** (already persisted) relations that have been modified, use `save(cascade: true)`:

```php
$user = User::find(1);
$user->profile->bio = 'Updated bio'; // Modify existing relation

$user->save(cascade: true); // Required to persist changes on existing relations
```

> 💡 **Tip**: `save(cascade: true)` is only necessary when modifying already-persisted related entities. For new
> relations, a simple `save()` is sufficient.

### Working with collections

```php
$user = User::find(1);

// Append to existing collection
$user->posts[] = $newPost;
$user->save(); // New post is saved automatically

// Modify existing post in collection
$user->posts[0]->title = 'Updated title';
$user->save(cascade: true); // Required for existing entity
```

### Removing relations

```php
// Clear a One-to-One / Many-to-One relation
$user->profile = null;
$user->save();

// Remove from collection
$roles = $user->roles;
unset($roles[0]);
$user->save();

// Clear relation cache to force reload from DB
$user->getRelated()->unset('roles');
```

For `BelongsToMany`, removing an entity from the collection removes its pivot link, not the target entity.
For `HasMany`, the historical behavior deletes explicitly removed children when the parent is saved.
Clearing the relation cache does not detach or delete anything in the database.

The explicit `orphanRemoval` policy, available since v1.5.0, distinguishes detachment from deletion. See
[Relationship lifecycle](relationship-lifecycle.md) for collection replacement, filtered views, the `Lifecycle` service,
transaction boundaries and the planned v2 migration.

---

## Pivot Data (Many-to-Many)

When working with `BelongsToMany` relationships, you often need to access additional columns from the pivot table (e.g.,
timestamps, quantities, or status flags). Use `getPivot()` to retrieve this data.

### Accessing pivot data

```php
#[BelongsToMany(
    target: Role::class,
    name: 'roles',
    pivotTable: 'user_role',
    columnsFrom: ['id' => 'user_id'],
    columnsTo: ['role_id' => 'id'],
)]
class User extends MagicEntity {}
```

Given a pivot table `user_role` with additional columns:

```sql
CREATE TABLE user_role (
    user_id INT,
    role_id INT,
    assigned_at DATETIME,
    assigned_by INT,
    PRIMARY KEY (user_id, role_id)
);
```

Access pivot data on related entities:

```php
$user = User::find(1);

foreach ($user->roles as $role) {
    $pivot = $role->getPivot();
    
    // Get pivot keys (foreign keys)
    $pivot->getKeys();
    // ['user_id' => 1, 'role_id' => 5]
    
    // Get additional pivot data
    $pivot->getData();
    // ['assigned_at' => '2025-01-15 10:30:00', 'assigned_by' => 42]
}
```

> ℹ️ **Note**: Version 1.7.0 returns only the key of the current entity (`user_id`) and no additional data when it reads
> a relationship ([issue #241](https://github.com/hectororm/hectororm/issues/241)). Upgrade to 1.7.1 or later to read
> both keys and the additional columns. A grouped or distinct relationship query still selects only the key of the
> current entity.

### PivotData API

| Method                 | Return Type | Description                                     |
|------------------------|-------------|-------------------------------------------------|
| `getKeys()`            | `array`     | Foreign key columns linking the two entities    |
| `getData()`            | `array`     | Additional columns from the pivot table         |
| `setData(array, bool)` | `void`      | Set pivot data (second param: replace or merge) |

> ⚠️ **Warning**: Hector reads the pivot columns through the aliases `PIVOT_KEY_<column>` and `PIVOT_DATA_<column>`.
> These two prefixes are reserved: a column of the target table whose name starts with one of them is read as pivot
> data.

### Modifying pivot data

Since **1.7**, the linked entities always supply `user_id` and `role_id` on insert and update. Pass only
additional columns to `setData()`, using their exact names in the pivot schema. On save, Hector ignores key
columns, unknown names and numeric assignment tuples. If no additional columns remain, an existing link is
left untouched.

```php
$role = $user->roles[0];
$pivot = $role->getPivot();

// Replace the additional data
$pivot->setData(['assigned_at' => date('Y-m-d H:i:s')]);

// Merge with existing data
$pivot->setData(['assigned_by' => 42], replace: false);

$user->save(cascade: true);
```

> ⚠️ **Warning**: `getPivot()` returns `null` for entities not loaded through a ManyToMany relationship.

---

## Without foreign keys

If your database does not declare foreign keys, always declare column mappings manually. Otherwise Hector applies the
same-name default described in [Default columns](#default-columns), which can match unrelated rows.

```php
#[HasOne(
    target: Company::class,
    name: 'company',
    columns: ['company_id' => 'id']
)]
class Employee extends MagicEntity {}
```

---

## Using relationship builders

Relationship builders allow dynamic filtering or querying of related records:

```php
$builder = $user->getRelated()->getBuilder('posts');
$recentPosts = $builder
    ->where('status', 'published')
    ->where('created_at', '>=', '2025-01-01')
    ->orderBy('created_at', 'DESC')
    ->limit(5)
    ->all();
```

> 💡 **Tip**: The builder is independent of the cached relation. It always queries the database.

---

## Utilities & debugging

The `getRelated()` object gives access to utilities for managing relationships.

### API Reference

| Method                     | Description                                        |
|----------------------------|----------------------------------------------------|
| `get(string $name)`        | Get related entity or collection (lazy-loads)      |
| `set(string $name, $val)`  | Assign a related entity or collection              |
| `isset(string $name)`      | Check if relation is already loaded                |
| `unset(string $name)`      | Clear cached relation (will reload on next access) |
| `exists(string $name)`     | Check if relation is declared on entity            |
| `getBuilder(string $name)` | Get a query builder for the relation               |
| `save(bool $cascade)`      | Save all loaded relations                          |

### Examples

```php
// Get relation (lazy-loads if not cached)
$profile = $user->getRelated()->get('profile');

// Assign relation
$user->getRelated()->set('profile', $newProfile);

// Check if already loaded (no DB query)
if ($user->getRelated()->isset('posts')) {
    // ...
}

// Check if relation exists on entity
if ($user->getRelated()->exists('comments')) {
    // ...
}

// Clear cache to force reload
$user->getRelated()->unset('posts');
$freshPosts = $user->posts; // Reloads from DB
```

---

## Best practices

* Use named parameters for clarity and readability
* Define `columns` explicitly in absence of foreign keys
* Declare filtering options (`where`, `orderBy`, `groupBy`, `having`, `limit`) as named parameters directly in the
  relationship attribute
* Use `with()` to improve performance via eager loading
* Prefer `getBuilder()` for dynamic queries
* For polymorphic relationships, declare `MorphMany` / `MorphOne` on the parents and `MorphTo` on the child, with an
  explicit `discriminator`; do not emulate them with a `where` filter
