# Vert.x Cassandra Persistor [![Build Status](https://travis-ci.org/nea/vertx-mod-cassandra-persistor.svg?branch=master)](https://travis-ci.org/nea/vertx-mod-cassandra-persistor)
This very simple [Vert.x][1] module allows to store and retrieve data from a [Cassandra][2] instance or cluster. It uses the [DataStax Java Driver 2.1][3] (*defaults and characteristics from the driver are implicitly used*).

It is loosely based on the Vert.x [MongoDB persistor][4] and not optimized for highest performance but straight-forward integration with Cassandra. 

* Module `com.insanitydesign~vertx-mod-cassandra-persistor~X.X.X`
* Worker Verticle
* EventBus JSON-based
* CQL3

For a full version history go [here][5].

  [1]: http://vertx.io
  [2]: http://cassandra.apache.org/
  [3]: http://www.datastax.com/documentation/developer/java-driver/2.0
  [4]: https://github.com/vert-x/mod-mongo-persistor
  [5]: https://github.com/nea/vertx-mod-cassandra-persistor/wiki/Version-History