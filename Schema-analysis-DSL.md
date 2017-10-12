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

If you just need to check if a given table is present you can use `#has_table?`:

``` ruby
schema.has_table?(:users)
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

`#has_field?` can be used to check if a table has a given field:

``` ruby
schema.table(:users).has_field?(:email)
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

There are several methods that check an index existance:

``` ruby
# check index by it's name
schema.table(:users).has_index?(:users_email_index)

# check if table has any index on given columns (exactly in that order)
schema.table(:users).has_index_on?(:email)
schema.table(:users).has_index_on?(:first_name, :last_name)

# check if table has a unique index on given columns
schema.table(:users).has_unique_index_on?(:first_name, :last_name)
```

`#has_index_on?` and `#has_unique_index_on?` only search for indexes on table
columns; they ignore expression indexes like `lower(email)`.

#### Index columns

Indexed columns and expressions can also be queried for their attributes:

``` ruby
index = schema.table(:users).index(:users_email_index)

index.columns.first.name        # name of the field (e.g. :name) or full expression string (like "lower(email)")
index.columns.first.expression? # is it an expression
index.columns.first.asc?        # is the column order ascending in the index
index.columns.first.desc?       # is the column order descending in the index
```