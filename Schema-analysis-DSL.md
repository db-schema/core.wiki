After applying the schema to your database DbSchema exposes it's current structure
as a `DbSchema::Definitions::Schema` object at `DbSchema.current_schema`.

``` ruby
schema = DbSchema.current_schema
```

*This method does not query the database in any way, it just returns a pre-cached object.*

`DbSchema::Definitions::Schema` instance is a nested structure describing all tables, fields,
indexes, enum types etc; you can inspect them in various ways.

### Tables

You can get a table definition with `#table`:

``` ruby
schema.table(:users)
# or just
schema[:users]
```

### Fields

Table's `#field` method returns a field definition:

``` ruby
schema.table(:users).field(:email)
# or
schema[:users][:email]
```

Fields have a set of attributes you can query:

``` ruby
field = schema.table(:users).field(:email)

field.name         # this field's name
field.primary_key? # is the field a PRIMARY KEY
field.null?        # is the field nullable (NOT NULL fields return false)
field.type         # the field's type as a symbol
field.default      # the field's default value
field.attributes   # the field's type-specific attributes
```

### Indexes

Index definition may be obtained with a `Table#index` method and queried for their attributes:

``` ruby
index = schema.table(:users).index(:users_email_index)

index.name      # name of the index (in case you wonder)
index.unique?   # is the index unique
index.type      # the type of this index as a symbol (:btree, :gist etc)
index.condition # condition of the index (if it is a partial index)
```