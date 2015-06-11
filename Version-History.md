* 0.5.0
    * Fixed credentials and keyspace configuration usage (thanks to [mismatch](https://github.com/mismatch))
    * Updated DataStax Driver to 2.1.6 and Vertx to 2.1.5
* 0.4.1
    * Disabled multi-threaded flag from mod.json
* 0.4.0
    * Added batched actions handler, processing an array of actions
* 0.3.6
    * Added additional age handling on cached statements for optimized overflow replacement
* 0.3.5
    * Added prepared statement configuration, changed caching and handling
* 0.3.4
    * Updated Vert.x (2.1.2) and Cassandra Driver (2.1.0) version
* 0.3.3 (*thanks to [andyjduncan](https://github.com/andyjduncan)*)
    * Added caching of prepared statements and prepare action
* 0.3.2
    * Fixed/Added string date handling for prepared statements
* 0.3.1
    * Fixed CQL3 Blob data ByteBuffer handling
* 0.3.0
    * Added additional configuration options (e.g. compression)
* 0.2.1
    * Changed return format of `prepared`
* 0.2.0
    * Added support for PreparedStatements
* 0.1.1
    * Changed group-id and default module address
* 0.1.0
    * Added `raw` batch support 
* 0.0.3
    * Added support for basic `map`s
    * Added support for `date` type
* 0.0.2
    * Added support to configure a port
    * Added embedded Cassandra-Unit test support
* 0.0.1
    * Basic `raw` statement support