Conditional migrations allow you to customize the transition to the desired
database structure or migrate some data.

While basic DbSchema usage comes down to describing the database schema your application
relies upon and letting DbSchema do the work, there are cases when it cannot correctly
infer the required operations. You can't rename a table just by changing it's name in the
schema definition because that would result in that table being deleted and a similar
table with the new name created from scratch (deleting all your data). Also the schema
definition describes only the structure of your DB, so it cannot migrate your data.

This is where conditional migrations come in. They look like a common ActiveRecord
migration describing the actions required to migrate the structure and data, but they
also define the conditions under which the migration will get run.

``` ruby
db.migrate do |migration|
  migration.apply_if do |schema|
    schema.has_table?(:people)
  end

  migration.skip_if do |schema|
    schema.has_table?(:users)
  end

  migration.run do |migrator|
    migrator.rename_table :people, to: :users
  end
end
```

The `apply_if` block defines a positive condition while the `skip_if` block defines a negative one;
so the migration will only run if all `apply_if` conditions return `true` and all `skip_if` conditions
return `false`.

Then the `run` block defines the body of this migration - it yields a migrator object that provides
an interface for all supported operations (`create_table`, `add_index`, `drop_enum` etc).