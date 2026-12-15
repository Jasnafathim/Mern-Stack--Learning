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

Data in MongoDB is organized in three levels:

- Database holds collections
- Collection holds documents (similar to a table)
- Document is a single record made of field and value pairs

```json
{
  name: "Jasna",
  age: 26,
  course: "Mern Stack",
  skills: ["HTML", "JavaScript", "Nodejs"]
}
```
To work with MongoDB, you will mostly use three tools:

- **MongoDB Atlas** is the cloud service that hosts your database online, with a free tier for learning.

- **MongoDB Shell (mongosh)** is the command-line tool for running queries and commands.

- **MongoDB Compass** is the graphical app for viewing and managing data visually.

| Tool | What it is | Where it runs |
|------|------------|---------------|
| **MongoDB Atlas** | Cloud-hosted MongoDB database service | Online (AWS, Azure, Google Cloud) |
| **MongoDB Shell (mongosh)** | Command-line tool to run MongoDB commands | Terminal |
| **MongoDB Compass** | GUI app to view and manage data visually | Local computer |

Atlas hosts the database, while Shell and Compass are two ways to work with it. Both can connect to a local database or an Atlas one.

### 1. MongoDB Atlas

A fully managed cloud database service from MongoDB. No server needs to be installed or maintained manually.

**Key features**

* Free tier (M0 cluster) for learning and small projects
* Automatic backups, security, and scaling
* Accessible from anywhere with a connection string
* Built-in tools for browsing data, monitoring, and search

**Getting started**

1. Create a free account at [mongodb.com/atlas](https://www.mongodb.com/atlas).
2. Create a free cluster (M0).
3. Create a **database user** (username and password).
4. Under **Network Access**, add the current IP address (or `0.0.0.0/0` for testing only).
5. Click **Connect** and copy the connection string.

```text
mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/school
```

### 2. MongoDB Shell (mongosh)

A command-line interface for connecting to MongoDB and running commands and JavaScript.

```bash
# Local database
mongosh

# Atlas
mongosh "mongodb+srv://cluster0.xxxxx.mongodb.net/school" --username <username>
```
**Useful for**

* Running queries and CRUD commands quickly
* Writing scripts and automating tasks
* Learning MongoDB command syntax

### 3. MongoDB Compass

A graphical tool for working with data without typing every command.

* **Local connection:** `mongodb://localhost:27017`
* **Atlas connection:** paste the Atlas connection string and click **Connect**

**Features**

* Browse databases, collections, and documents
* Insert, edit, and delete documents with forms
* Build queries with filters
* Create indexes and view their performance
* Build aggregation pipelines visually
* Use the built-in **MongoDB Shell** panel for commands

### Which tool to use?

* **Atlas** for a cloud database for projects or deployment
* **Shell** for practicing commands and writing scripts
* **Compass** for viewing data visually, especially for beginners

## MongoDB Commands

MongoDB commands are instructions we type in the MongoDB Shell (`mongosh`) to work with a database. With them we can create databases and collections, add, read, update and delete data, filter results, and speed up searches.

### 1. show databases

Lists all the databases on the connected MongoDB server, along with the size of each one on disk. It is the same as `show dbs`, which is the shorter form.

```js
show databases
```

**Output:**

```text
admin     0 B
local     0 B
```

### 2. use admin

Switches to the existing `admin` database.

```js
use admin
```

**Output:**

```text
switched to db admin
```

### 3. use school

Switches to `school`. Since it isn't in the list, MongoDB doesn't create it yet. It is created only when you add data.

```js
use school
```

To make `school` appear, add data and check again:

```js
db.students.insertOne({ name: 'jasna', age: 26, position: 'trainee' })
show databases
```

**Output:**

```text
admin     0 B
local     0 B
school   8.00 KiB
```

## Collection Commands

A collection is a group of documents inside a database, similar to a table in SQL. Before running these, select a database with `use school`.

### 1. show collections

Lists all collections in the current database. If the database has no collections, nothing is printed. `show tables` does the same thing.

```js
show collections
```

### 2. db.createCollection()

Creates a new, empty collection.

**Syntax:**

```js
db.createCollection('<collection_name>')
```

**Example:**

```js
db.createCollection('students')
```

**Output:**

```text
{ ok: 1 }
```
2. db.createCollection()

Creates a new, empty collection.

```bash
db.createCollection('<collection_name>')

db.createCollection('students')
```
