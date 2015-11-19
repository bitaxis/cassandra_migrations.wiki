Other rake tasks:

### Rolling back multiple migrations
* **rake cassandra:rollback STEP=2** Rolls back 2 migrations
* **rake cassandra:test:prepare** Loads current schema into test environment (Sorthand for `cassandra:migrate:reset RAILS_ENV=test`)
* **rake cassandra:version** Prints the latest applied migration version
