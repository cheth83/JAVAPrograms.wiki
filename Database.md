All **DBMS** have an underlying model that structures how data is stored and accessed. A **RDBMS** is a DBMS that employs the relational data model. In this model, data is organized into tables, which in the context of RDBMSs are more formally referred to as relations. RDBMS typically employ Structured Query Language (SQL) for managing and accessing data held within the database.  

Horizontal scaling, or scaling out - add more servers.  
Vertical scaling, or scaling up - add more resource (RAM, storage, CPU, etc) to existing servers.  

Limitations with RDMBS:  
1. relational model is designed to ensure consistency, meaning clients querying the same database will always see the latest data. But if you do horizontal scaling, it'll be difficult to achieve consistency.  
2. relational model was designed to manage structured data, or some kind of predetermined way, but today's needs are to store unstructured data like email message, photo/video, etc.  

**NoSQL**  
for referring to DBMS that doesn't employ the relational model,   
**Key-value store**	Redis, MemcacheDB  
**Columnar database**	Cassandra, Apache HBase  
**Document store**	MongoDB, Couchbase  
**Graph database**	OrientDB, Neo4j  

**(Immediate) Consistency** - refers to the idea that any read operation will return the most recent data written to the database. In a distributed database designed for strong consistency, any data written to one node will be immediately available on all other nodes; otherwise, an error will occur.  
**Eventual consistency** - This means that newly written data is made available on other nodes in the database eventually (usually in a matter of a few milliseconds), though not necessarily immediately. This has the benefit of improving the availability of one’s data: even though you may not see the very latest data written, you can still view an earlier version of it instead of receiving an error.

**normalized data** - is data that’s been organized in a way to eliminate redundancies — meaning that the database takes up as little storage space as possible — while a schema is an outline of how the data in the database is structured.  
While NoSQL databases are equipped to handle normalized data and they are able to sort data within a predefined schema, their respective data models usually allow for **far greater flexibility than the rigid structure** imposed by relational databases. Because of this, NoSQL databases have a reputation for being a better choice for storing semi-structured and unstructured data. 

Characteristics of NoSQL
1. Maximize availability at the expense of consistency.


Master data -> like user roles, access/permission etc.  
transactional data -> application data.  


**Database versioning tools**.  
flyway.  
liquibase. 