### MongoDB

MongoDB is a NoSQL database management system used to store, manage, and retrieve data. It stores data in a flexible, JSON-like format called documents instead of using traditional rows and columns like relational databases. It is commonly used in web applications to handle large amounts of data.

Main Features:

1. **Document-Oriented**: Stores data in JSON-like documents instead of rows and columns.
2. **Schema-Less**: Allows documents in the same collection to have different structures.
3. **High Performance**: Provides fast data storage and retrieval.
4. **Scalability**: Supports horizontal scaling using sharding.
5. **Replication**: Maintains multiple copies of data for better availability.
6. **Indexing**: Uses indexes to improve query performance.
7. **Aggregation**: Allows processing and analyzing large amounts of data.
8. **High Availability**: Uses replica sets to keep data available even if a server fails.

**Example**, in a student management system, MongoDB can store student details such as name, age, and course in a document.

```json
{
  "name": "Jasna",
  "age": 26,
  "course": "Mern Stack"
}
```

Difference Between MongoDB and SQL

Introduction:

MongoDB and SQL are used to store and manage data, but they follow different approaches. SQL databases are relational databases that store data in tables with rows and columns, whereas MongoDB is a NoSQL database that stores data in flexible, JSON-like documents. SQL uses a fixed schema, while MongoDB supports a flexible schema.

Differences:

MongoDB

SQL

NoSQL database

Relational database

Stores data in documents

Stores data in tables

Uses collections

Uses tables

Supports flexible schema

Uses predefined schema

Stores data in BSON format

Stores data in rows and columns

Uses MongoDB Query Language (MQL)

Uses Structured Query Language (SQL)

Supports horizontal scaling

Traditionally supports vertical scaling

Example: MongoDB

Examples: MySQL, Oracle, PostgreSQL
