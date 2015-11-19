## Additional Table Options

The create_table method allow do pass a hash of options for:

* Clustering Order (clustering_order): A string such as 'a_decimal DESC'
* Compact Storage (compact_storage): Boolean, true or false
* Wait before GC (gc_grace_seconds): Default: 864000 [10 days]
* Others: See [CQL Table Properties](http://www.datastax.com/documentation/cql/3.1/cql/cql_reference/tabProp.html)

Cassandra Migration will attempt to pass through the properties to the CREATE TABLE command.

Examples:

```ruby
class WithClusteringOrderMigration < CassandraMigrations::Migration
  def up
    create_table :collection_lists, options: {
                                      clustering_order: 'a_decimal DESC',
                                      compact_storage: true,
                                      gc_grace_seconds: 43200
                                    } do |t|
      t.uuid :id, :primary_key => true
      t.decimal :a_decimal
    end
  end
end
```
#### Using Alternate/Additional Keyspaces

The using_keyspace method in a migration allows to execute that migration in
the context of a specific keyspace:

```ruby
class WithAlternateKeyspaceMigration < CassandraMigrations::Migration
  def up
    using_keyspace('alternative') do
      create_table :collection_lists, options: {compact_storage: true} do |t|
        t.uuid :id, :primary_key => true
        t.decimal :a_decimal
      end
    end
  end
end
```

If using multiple keyspaces, read about [[Using Multiple Keyspaces]].

## Collections

Support for Cassandra collections are provided via the list, set and map column types.

```ruby

class CollectionsListMigration < CassandraMigrations::Migration
  def up
    create_table :collection_lists do |t|
      t.uuid :id, :primary_key => true
      t.list :my_list, :type => :string
      t.set :my_set, :type => :float
      t.map :my_map, :key_type => :uuid, :value_type => :float
    end
  end
end

```