## Introduction

You can run Cassandra locally (or on another machine) as a Docker container.  Doing so can be more advantageous over installing Cassandra natively on your machine, as the setup is easier.  See [Docker Hub](https://hub.docker.com/_/cassandra/) for more information.

## Docker Compose

You can manage Cassandra on your development setup using Docker Compose.  Here is a sample docker-compose.yml file:

```
version: '3.1'

services:
  cassandra:
    container_name: cassandra
    image: cassandra:3.11.2
    ports:
      - 9042:9042
```

With the above file in place, simply run `docker-compose up -d`, and a single-node Cassandra will be up and running.