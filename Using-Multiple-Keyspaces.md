The overall workflow for a multiple keyspace environment consists of multiple "sections" in your `config/cassandra.yml` file, which are outlined as follows:

1. Default keyspace environments
1. Additional keyspace #1 environments
1. Additional keyspace #2 environments
1. Etc.

## Default Keyspace Environments

First, define the default keyspace environments in `config/cassandra.yml` using canonical Rails conventions.  For example:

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

Now, for each additional keyspace your application is to work with, define the keyspace environments for it.  Each additional keyspace environment is to be named using the `{name}`-`{environment}` convention.  For example:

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

Note that while `{name}` ought to be chosen to indicate the keyspace's purpose, the actual choices of keyspace names is up to you.

## Targeting Additional Keyspace(s) With Migrations

When targeting an additional keyspace with a migration, invoke the `use_keyspace` method and provide the migration logic with the supplied block, like so:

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




- define all of your keyspaces/environment combinations as separate environments
  in `cassandra.yml`. You probably want to keep your main or default keyspace as
  just plain `development` or 'production`, especially if you're using the
  queries stuff (so as to confuse Rails as little as possible)
- make sure to run `rake cassandra:create` for all of them
- if you use `using_keyspace` in all your migrations for keyspaces defined in
  environments other than the standard Rails ones, you won't have to run them for
  each 'special' environment.

> *Side Note*: If you're going to be using multiple keyspaces in one application
> (specially with cql-rb), you probably want to just fully qualify your table names
> in your queries rather than having to call `USE <keyspace>` all over the place.
> Specially since cql-rb encourages you to only have one client object per application.