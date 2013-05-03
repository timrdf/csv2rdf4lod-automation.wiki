### What we will cover

This page describes how to generate an ERD diagram of an unknown mysql database (e.g. [corpwatch's](http://api.corpwatch.org/documentation/db_dump/corpwatch_api_tables_mysql.tar.gz)).

### Let's get to it

http://schemaspy.sourceforge.net/

```
java -jar schemaSpy.jar -t <dbType> -db <dbName> [-s <schema>] -u <user> [-p <password>] -o <outputDir>
```

```
java -jar schemaSpy_5.0.0.jar -dbhelp

Built-in database types and their required connection parameters:
...
 mysql:
  MySQL
   -host   	hostname[:port] host where database resides with optional port
   -db   	database name
...
```

```
java -jar schemaSpy.jar -t mysql -db <dbName> [-s <schema>] -u <user> [-p <password>] -o <outputDir>
```