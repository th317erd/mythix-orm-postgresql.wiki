# class `PostgreSQLConnection` extends [SQLConnectionBase](https://github.com/th317erd/mythix-orm-sql-base/wiki) [📜](https://github.com/th317erd/mythix-orm-postgresql/blob/main/lib/postgresql-connection.js#L28)

Mythix ORM connection driver for PostgreSQL.

 This inherits from [SQLConnectionBase](https://github.com/th317erd/mythix-orm-sql-base/wiki)
 and so gets most of its SQL functionality from its parent class.


### **<a name="property-DefaultQueryGenerator"></a>static property `PostgreSQLConnection::DefaultQueryGenerator` = `PostgreSQLQueryGenerator`** [📜](https://github.com/th317erd/mythix-orm-postgresql/blob/main/lib/postgresql-connection.js#L31)



<br>

### **<a name="property-dialect"></a>static property `PostgreSQLConnection::dialect` = `"postgresql"`** [📜](https://github.com/th317erd/mythix-orm-postgresql/blob/main/lib/postgresql-connection.js#L29)



<br>

### **<a id="method-constructor"></a>method `PostgreSQLConnection::constructor`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `PostgreSQLConnection`** [📜](https://github.com/th317erd/mythix-orm-postgresql/blob/main/lib/postgresql-connection.js#L56)
Create a new `PostgreSQLConnection` instance.

 **Arguments**:
  * `options`?: `object`

       Options to provide to the connection. All options are optional, though `models`
            is required before the connection is used. If not provided here to the constructor,
            the application models can always be provided at a later time using the
            [Connection.registerModels](https://github.com/th317erd/mythix-orm/wiki/ConnectionBase#method-registerModels) method.
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `bindModels` | `boolean` | `true` | Bind the models provided to this connection (see the Mythix ORM [Connection Binding](https://github.com/th317erd/mythix-orm/wiki/ConnectionBinding) article for more information). |
       | `connectionTimeout` | `number` | `60000` | Number of milliseconds to wait for connection. |
       | `host` | `string` | `undefined` | The domain/host used to connect to the database. |
       | `idleTransactionTimeout` | `number` | `undefined` | Number of milliseconds before terminating any session with an open idle transaction. |
       | `logger` | Logger Interface | `undefined` | Assign a logger to the connection. If a logger is assigned, then every query (and every error) will be logged using this logger. |
       | `maxPoolConnections` | `number` | `10` | Maximum number of clients the connection pool should contain. |
       | `models` | `Array<Model>` | `undefined` | Models to register with the connection (these models will be bound to the connection if the `boundModels` option is `true`).
       | `password` | `string` | `undefined` | The password used to connect to the database. |
       | `port` | `string` | `5432` | The port used to connect to the database. |
       | `queryGenerator` | [QueryGenerator](https://github.com/th317erd/mythix-orm/wiki/QueryGeneratorBase) | [PostgreSQLQueryGenerator](./PostgreSQLQueryGenerator) | Provide an alternate `QueryGenerator` interface for generating SQL statements for PostgreSQL. This is not usually needed, as the `PostgreSQLConnection` itself will provide its own generator interface. However, if you want to customize the default query generator, or want to provide your own, you can do so using this option. |
       | `queryTimeout` | `number` | `15000` | Number of milliseconds before a query call will timeout. |
       | `statementTimeout` | `number` | `15000` | Number of milliseconds before a statement in query will time out. |
       | `user` | `string` | `undefined` | The username used to connect to the database. |

 **Return value**: `PostgreSQLConnection`


<br>

### **<a id="method-formatResultsResponse"></a>method `PostgreSQLConnection::formatResultsResponse`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`sql`: `string`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`result`: `any`,<br>): `{ rows: Array<any>, columns: Array<string> }`** [📜](https://github.com/th317erd/mythix-orm-postgresql/blob/main/lib/postgresql-connection.js#L284)
Format the response from PostgreSQL for a `SELECT`
 or `RETURNING` statement.

 **Arguments**:
  * `sql`: `string`

       The SQL statement that was executed.
  * `result`: `any`

       The response from PostgreSQL.

 **Return value**: `{ rows: Array<any>, columns: Array<string> }`

   The formatted response, containing all the rows returned by the query, and all
   projected columns. The columns are converted to names only, so as to keep the
   query interface consistent across all database drivers Mythix ORM supports.


<br>

### **<a id="method-query"></a>method `PostgreSQLConnection::query`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`sql`: `string`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `any`** [📜](https://github.com/th317erd/mythix-orm-postgresql/blob/main/lib/postgresql-connection.js#L213)
A raw query interface for the PostgreSQL database.

 This method is used internally to execute all
 SQL statements generated against PostgreSQL. For
 `SELECT` or `RETURNING` SQL statements, this will
 return the results in a formatted object: `{ rows: [ ... ], columns: [ ... ] }`.

 **Arguments**:
  * `sql`: `string`

       The fully formed SQL statement to execute.
  * `options`?: `object`

       Options for the operation.
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `logger` | Logger Interface | `undefined` | If provided, then the query and any errors encountered will be logged |
       | `logResponse` | `boolean` | `false` | If `true`, then the response from PostgreSQL will be logged |
       | `parameters` | `Array` or `Object` | `undefined` | Parameters to bind for [pg](https://node-postgres.com/features/queries) |

 **Return value**: `any`

   A `{ rows: [ ... ], columns: [ ... ] }` object if the statement is a
   `SELECT` statement, or a statement with a `RETURNING` clause. Otherwise
   the raw result from PostgreSQL will be returned for the statement executed.


<br>

### **<a id="method-transaction"></a>method `PostgreSQLConnection::transaction`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`callback`: `(connection: PostgreSQLConnection) => any`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `any`** [📜](https://github.com/th317erd/mythix-orm-postgresql/blob/main/lib/postgresql-connection.js#L322)
This method will start a transaction, or, if a transaction
 is already active, will instead start a `SAVEPOINT`.

 If an error is thrown in the provided `callback`, then the
 transaction or `SAVEPOINT` will be automatically rolled back.
 If the `callback` provided returns successfully, then the
 transaction will be committed automatically for you.

 **Arguments**:
  * `callback`: `(connection: PostgreSQLConnection) => any`

       The transaction connection is passed to this callback as soon as
            the transaction or `SAVEPOINT` is started. This often isn't needed
            if the global [AsyncLocalStorage](https://github.com/th317erd/mythix-orm/wiki/AsyncStore) context is supported and in-use
            (the default). If the [AsyncLocalStorage](https://github.com/th317erd/mythix-orm/wiki/AsyncStore) context is not in-use,
            then this `connection` **must** be passed all the way through all
            database calls made inside this callback.
  * `options`?: `object`

       Options for the transaction operation. This includes the options listed below, as well as any
            options that can be passed to [PostgreSQLConnection.query](./PostgreSQLConnection#user-content-method-query). The `lock` options object has
            one PostgreSQL specific sub-option named `mode`, that can be one of `ACCESS EXCLUSIVE` (the default),
            `EXCLUSIVE`, or `ACCESS SHARE`. To understand what these do, refer to the [PostgreSQL documentation](https://www.postgresql.org/docs/15/sql-begin.html).
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `connection` | `PostgreSQLConnection` | `undefined` | The connection to use for the operation. This is generally only needed if you are already inside a transaction, and need to supply the transaction connection to start a sub-transaction (a `SAVEPOINT`). |
       | `lock | [Lock Mode](https://github.com/th317erd/mythix-orm/wiki/ConnectionBase#method-getLockMode) | `undefined` | Specify the lock mode for the transaction. See [ConnectionBase.getLockMode](https://github.com/th317erd/mythix-orm/wiki/ConnectionBase#method-getLockMode) for more information. |

 **Return value**: `any`

   Return the result of the provided `callback`.


<br>



<br>



