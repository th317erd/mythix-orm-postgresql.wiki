# class `PostgreSQLQueryGenerator` extends [SQLQueryGeneratorBase](https://github.com/th317erd/mythix-orm-sql-base/wiki/SQLQueryGeneratorBase) [📜](https://github.com/th317erd/mythix-orm-postgresql/blob/main/lib/postgresql-query-generator.js#L17)

The query generator interface for PostgreSQL.

 See [SQLQueryGeneratorBase](https://github.com/th317erd/mythix-orm-sql-base/wiki/SQLQueryGeneratorBase)
 for a better understanding of this class. This modifies some of
 the methods provided by [SQLQueryGeneratorBase](https://github.com/th317erd/mythix-orm-sql-base/wiki/SQLQueryGeneratorBase)
 for PostgreSQL specific syntax.


### **<a id="method-generateTruncateTableStatement"></a>method `PostgreSQLQueryGenerator::generateTruncateTableStatement`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>)** [📜](https://github.com/th317erd/mythix-orm-postgresql/blob/main/lib/postgresql-query-generator.js#L116)
Generate a `TRUNCATE TABLE` statement.

 **Arguments**:
  * `Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model that defines the table to truncate.
  * `options`?: `object`

       Operation specific options.
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `cascade` | `boolean` | `true` | If `true`, then automatically truncate all tables that have foreign-key references to any of the named tables, or to any tables added to the group due to `CASCADE`. |
       | `continueIdentity` | `boolean` | `false` | If `true`, then auto-incrementing ids will not be reset. |
       | `onlySpecifiedTable` | `boolean` | `false` | If `true`, then only truncate this table. If `false` (the default), then all descendant tables (if any) are truncated as well. |


<br>



<br>



