All **DBMS** have an underlying model that structures how data is stored and accessed.  

A **RDBMS** is a DBMS that employs the relational data model. In this model, data is organized into tables, which in the context of RDBMSs are more formally referred to as relations. RDBMS typically employ Structured Query Language (SQL) for managing and accessing data held within the database.  

Limitations with RDMBS:  
1. relational model is designed to ensure consistency, meaning clients querying the same database will always see the latest data. But if you do horizontal scaling, it'll be difficult to achieve consistency.  
2. relational model was designed to manage structured data, or some kind of predetermined way, but today's needs are to store unstructured data like email message, photo/video, etc.  

**NoSQL** -   
Non-relational or distributed DBMS,   
**Key-value store**	Redis, MemcacheDB  
**Columnar database (tables with rows and dynamic columns)**	Cassandra, Apache HBase  
**Document store (JSON documents)**	MongoDB, Couchbase  
**Graph database (nodes & edges)**	OrientDB, Neo4j  

Characteristics of NoSQL
1. Maximize availability at the expense of consistency.  


**Differences**  
RDBMS - Vertical scaling, or scaling up - add more resource (RAM, storage, CPU, etc) to existing servers.  
NoSQL - Horizontal scaling, or scaling out - add more servers.  

**(Immediate) Consistency** - refers to the idea that any read operation will return the most recent data written to the database. In a distributed database designed for strong consistency, any data written to one node will be immediately available on all other nodes; otherwise, an error will occur.  
**Eventual consistency** - This means that newly written data is made available on other nodes in the database eventually (usually in a matter of a few milliseconds), though not necessarily immediately. This has the benefit of improving the availability of one’s data: even though you may not see the very latest data written, you can still view an earlier version of it instead of receiving an error.

**normalized data** - is data that’s been organized in a way to eliminate redundancies — meaning that the database takes up as little storage space as possible — while a schema is an outline of how the data in the database is structured.  
While NoSQL databases are equipped to handle normalized data and they are able to sort data within a predefined schema, their respective data models usually allow for **far greater flexibility than the rigid structure** imposed by relational databases. Because of this, NoSQL databases have a reputation for being a better choice for storing semi-structured and unstructured data.  

because in SQL, data is normalized, **queries** for a single object or entity require you to join data from multiple tables. As your tables grow in size, the joins can become expensive. However, data in NoSQL databases is typically stored in a way that is optimized for queries. The rule of thumb when you use MongoDB is Data is that is accessed together should be stored together. Queries typically do not require joins, so the queries are very fast.  

### Date Model / NoSql Document Design Considerations
1. small number of rich documents, each embedding complex information, may sometimes be appropriate: in order to group together properties typically accessed or written at the same time. This potentially allows information to be read or written in a single operation.  
This helps with ACID properties being applied to operations.
2. large number of simple documents, each of which refers to others, may be appropriate when access-patterns are predictable, and data-size needs to be kept small, in order to reduce network-bandwidth consumption. Documents can refer to each other by key.  



**Types of Data**  
Master data -> like user roles, access/permission etc.  
transactional data -> application data.  

**Database versioning tools**  
flyway.  
liquibase. 



### Couchbase
Buckets in Couchbase DB  
1. Couchbase buckets exist both in memory and on disk.  
2. Ephemeral buckets exist only in memory.  
3. Memcached buckets: These are designed to be used alongside other database platforms, such as ones employing relational database technology.    
