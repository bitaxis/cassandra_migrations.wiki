> *Note*: This feature is available starting with version `1.3.0` of this gem.

The overall workflow for a multiple keyspace environment consists of multiple "sections" in your `config/cassandra.yml` file, outlined as follows:

1. A set of environments targeting the default keyspace.  Each application should have one set of these.
1. Additional environments targeting the additional keyspace.  Each application can have as many/few sets of these as needed.

## Default Keyspace Environments

First, define the environments for the default keyspace in `config/cassandra.yml` using canonical Rails conventions.  For example:

```yml
development:
  hosts:
    - 127.0.0.1
  port: 9042
  keyspace: my_app_dev
  replication:
    class: SimpleStrategy
    replication_factor: 1

test:
  hosts:
    - 127.0.0.1
  port: 9042
  keyspace: my_app_test
  replication:
    class: 'SimpleStrategy'
    replication_factor: 1

production:
  hosts:
    - 'cass1.my_app.biz'
    - 'cass2.my_app.biz'
    - 'cass3.my_app.biz'
  port: 9042
  keyspace: my_app
  username: myappuser
  password: password1
  replication:
    class: NetworkTopologyStrategy
    datacenter1: 3
    datacenter2: 2
```

## Additional Keyspace Environments

Now, for each additional keyspace your application is to work with, define a set of environments for it.  Each environment for an additional keyspace must be named using the `{name}`-`{environment}` convention.  For example:

```yml
data-development:
  hosts:
    - 127.0.0.1
  port: 9042
  keyspace: my_data_dev
  replication:
    class: SimpleStrategy
    replication_factor: 1

data-test:
  hosts:
    - 127.0.0.1
  port: 9042
  keyspace: my_data_test
  replication:
    class: 'SimpleStrategy'
    replication_factor: 1

data-production:
  hosts:
    - 'cass1.my_app.biz'
    - 'cass2.my_app.biz'
    - 'cass3.my_app.biz'
  port: 9042
  keyspace: my_data
  username: myappuser
  password: password1
  replication:
    class: NetworkTopologyStrategy
    datacenter1: 3
    datacenter2: 2
```

While `{name}` ought to be chosen to indicate the keyspace's purpose, the actual keyspace names is up to you.  In addition, you should also have the same number of environments for each additional keyspace as those for the default keyspace.

## Targeting Additional Keyspace(s) With Migrations

Now, when targeting an additional keyspace with a migration, invoke the `use_keyspace` method and supply the `{name}` to target the appropriate keyspace.  Then, provide migration logic within the supplied block, as shown below.

```ruby
class WithAlternateKeyspaceMigration < CassandraMigrations::Migration
  def up
    use_keyspace(:data) do
      create_table :collection_lists, options: {compact_storage: true} do |t|
        t.uuid :id, :primary_key => true
        t.decimal :a_decimal
      end
    end
  end
end
```

Once the block ends, migration target will revert to the default keyspace.

## Side Note

If you're going to be using multiple keyspaces in one application (especially with `cql-rb`), you probably want to just fully qualify your table names in your queries rather than having to call `USE <keyspace>` all over the place.

This is a good practice since cql-rb encourages you to only have one client object per application.
