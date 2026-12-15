# MongoDB – Complete Beginner's Guide

MongoDB is a NoSQL database used to store, manage, and retrieve application data. This guide explains each topic step by step, with simple explanations, commands, and example outputs.

## Table of Contents

1. [What is MongoDB?](#what-is-mongodb)
2. [Tools: Atlas, Shell and Compass](#tools-atlas-shell-and-compass)
3. [Installation and Setup](#installation-and-setup)
4. [Connecting Atlas with VS Code](#connecting-atlas-with-vs-code)
5. [Database Commands](#database-commands)
6. [Collection Commands](#collection-commands)
7. [CRUD Operations](#crud-operations)
8. [Operators](#operators)
9. [Sort, Limit and Skip](#sort-limit-and-skip)
10. [Projection](#projection)
11. [Indexes](#indexes)
12. [Aggregation Pipeline](#aggregation-pipeline)
13. [Summary](#summary)
14. [Resources](#resources)

---

## What is MongoDB?

MongoDB is a NoSQL database management system used to store, manage, and retrieve data. It stores data in a flexible, JSON-like format called **documents** instead of the traditional rows and columns of relational databases. It is commonly used in web applications to handle large amounts of data.

### Main Features

1. **Document-Oriented:** Stores data in JSON-like documents instead of rows and columns.
2. **Schema-Less:** Allows documents in the same collection to have different structures.
3. **High Performance:** Provides fast data storage and retrieval.
4. **Scalability:** Supports horizontal scaling using sharding.
5. **Replication:** Maintains multiple copies of data for better availability.
6. **Indexing:** Uses indexes to improve query performance.
7. **Aggregation:** Allows processing and analyzing large amounts of data.
8. **High Availability:** Uses replica sets to keep data available even if a server fails.

**Example:** In a student management system, MongoDB can store student details such as name, age, and course in a document.

### How Data Is Organized

Data in MongoDB is organized in three levels:

* **Database** holds collections
* **Collection** holds documents (similar to a table)
* **Document** is a single record made of field and value pairs

```json
{
  "name": "Jasna",
  "age": 26,
  "course": "MERN Stack",
  "skills": ["HTML", "JavaScript", "Nodejs"]
}
```

MongoDB stores documents in **BSON** (Binary JSON), a binary format that supports more data types than JSON. Field values can be strings, numbers, booleans, arrays, or embedded documents (nested objects).

### SQL vs MongoDB

| Feature | SQL | MongoDB |
|---------|-----|---------|
| Type | Relational database | NoSQL database |
| Data storage | Tables | Collections |
| Records | Rows | Documents |
| Fields | Columns | Key-value pairs |
| Querying | SQL queries | MongoDB query methods |
| Schema | Usually predefined table schemas | Flexible document schemas |
| Relationships | Foreign keys and joins | Embedded documents or references |

---

## Tools: Atlas, Shell and Compass

To work with MongoDB, you will mostly use three tools:

* **MongoDB Atlas** is the cloud service that hosts your database online, with a free tier for learning.
* **MongoDB Shell (mongosh)** is the command-line tool for running queries and commands.
* **MongoDB Compass** is the graphical app for viewing and managing data visually.

| Tool | What it is | Where it runs |
|------|------------|---------------|
| **MongoDB Atlas** | Cloud-hosted MongoDB database service | Online (AWS, Azure, Google Cloud) |
| **MongoDB Shell (mongosh)** | Command-line tool to run MongoDB commands | Terminal |
| **MongoDB Compass** | GUI app to view and manage data visually | Local computer |

Atlas hosts the database, while Shell and Compass are two ways to work with it. Both can connect to a local database or an Atlas one.

### MongoDB Atlas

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

### MongoDB Shell (mongosh)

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

### MongoDB Compass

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

### Which Tool to Use?

* **Atlas** for a cloud database for projects or deployment
* **Shell** for practicing commands and writing scripts
* **Compass** for viewing data visually, especially for beginners

---

## Installation and Setup

To work with a local database, download and install:

* **MongoDB Community Server**
* **MongoDB Shell (mongosh)**
* **MongoDB Compass** (optional, for the visual interface)

Then run these in the command prompt:

```bash
mongod    # starts the MongoDB server
mongosh   # opens the MongoDB shell (run in a separate terminal window)
```

> **Note:** On Windows, the installer often runs the server as a background service. If `mongod` shows an error that the port is already in use, the server is already running, and you can open `mongosh` directly.

---

## Connecting Atlas with VS Code

The **MongoDB for VS Code** extension lets you browse and query Atlas without leaving your editor.

1. Create an Atlas cluster, a database user, and add your IP address (see the Atlas steps above).
2. In VS Code, open **Extensions** (`Ctrl+Shift+X`), search for **MongoDB for VS Code**, and install it.
3. Click the **leaf icon** in the sidebar, then **Add Connection**.
4. Choose **Connect with Connection String**, paste your Atlas string, and click **Connect**.

You can then run commands in two ways:

* **MongoDB Shell:** right-click the connection and choose **Launch MongoDB Shell**. Normal commands such as `show dbs` work here.
* **Playground:** create a MongoDB Playground file and click **Play**. Playgrounds use JavaScript syntax, so some commands change:

| Shell (`mongosh`) | VS Code Playground |
|-------------------|--------------------|
| `show dbs` | `db.adminCommand({ listDatabases: 1 })` |
| `use school` | `use('school');` |
| `show collections` | `db.getCollectionNames()` |

> **Security:** Never commit your real connection string or password to GitHub. Keep it in a `.env` file and add `.env` to `.gitignore`.

---

## Database Commands

All commands below are run in the MongoDB Shell (`mongosh`).

### show databases

Lists all the databases on the connected MongoDB server, along with the size of each one on disk. It is the same as `show dbs`, which is the shorter form.

```js
show databases
```

**Output:**

```text
admin     0 B
local     0 B
```

> A new database does not appear in this list until it contains data.

### use admin

Switches to the existing `admin` database.

```js
use admin
```

**Output:**

```text
switched to db admin
```

### use school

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

To see which database you are currently in, run:

```js
db
```

### Built-in databases

| Database | Purpose |
|----------|---------|
| `admin` | Stores users and roles, and is used for administrative commands |
| `config` | Stores internal settings for sharded clusters |
| `local` | Stores data specific to one server, such as replication data |

### dropDatabase()

Deletes the currently selected database along with all its collections and documents. This cannot be undone.

```js
db.dropDatabase()
```

**Output:**

```text
{ ok: 1, dropped: 'school' }
```

---

## Collection Commands

A collection is a group of documents inside a database, similar to a table in SQL. Before running these, select a database with `use school`.

### show collections

Lists all collections in the current database. If the database has no collections, nothing is printed. `show tables` does the same thing.

```js
show collections
```

### createCollection()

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

> You can also skip this command. A collection is created automatically when you insert the first document.

### Capped collection

Creates a fixed-size collection. When it is full, the oldest documents are removed automatically to make room for new ones.

```js
db.createCollection('teacher', { capped: true, size: 10000000, max: 100 })
```

This creates `teacher` with a maximum size of about 10 MB (`size` is in bytes) and a maximum of 100 documents. `size` is required for capped collections, and `max` is optional.

### drop()

Deletes a collection and all the documents stored in it. This cannot be undone.

```js
db.teacher.drop()
```

**Output:**

```text
true
```

---

## CRUD Operations

CRUD stands for the four basic operations we perform on data in MongoDB:

| Letter | Operation | Purpose | Methods |
|--------|-----------|---------|---------|
| **C** | Create | Add new documents | `insertOne()`, `insertMany()` |
| **R** | Read | Get documents | `find()`, `findOne()` |
| **U** | Update | Change documents | `updateOne()`, `updateMany()` |
| **D** | Delete | Remove documents | `deleteOne()`, `deleteMany()` |

Before running these commands, select a database:

```js
use school
```

> The `ObjectId` values in the outputs are examples. Your values and counts will be different.

---

### Create

Create operations add new documents to a collection. If the collection doesn't exist, MongoDB creates it automatically.

#### insertOne()

Adds a **single** document to a collection. MongoDB automatically adds a unique `_id` field if you don't provide one.

**Syntax:**

```js
db.<collection_name>.insertOne({ field: value })
```

**Example:**

```js
db.students.insertOne({
  name: 'jasna',
  age: 26,
  position: 'trainee'
})
```

**Output:**

```text
{
  acknowledged: true,
  insertedId: ObjectId('6b191311d1c87ce3d8d3457f')
}
```

* `acknowledged: true` means MongoDB received and saved the document.
* `insertedId` is the unique `_id` given to the new document.

#### insertMany()

Adds **multiple** documents at the same time. The documents are passed inside an array `[ ]`.

**Syntax:**

```js
db.<collection_name>.insertMany([ { ... }, { ... } ])
```

**Example:**

```js
db.students.insertMany([
  { name: 'fathim', age: 25, position: 'employee' },
  { name: 'junaid', age: 27, position: 'apprentice' }
])
```

**Output:**

```text
{
  acknowledged: true,
  insertedIds: {
    '0': ObjectId('6b1928b8d1c87ce3d8d34580'),
    '1': ObjectId('6b1928b8d1c87ce3d8d34581')
  }
}
```

`insertedIds` lists the `_id` of each new document, numbered in the order they were inserted.

| Method | Adds | Input |
|--------|------|-------|
| `insertOne()` | One document | An object `{ }` |
| `insertMany()` | Many documents | An array of objects `[ { }, { } ]` |

---

### Read

Read operations get documents from a collection.

#### find()

Displays **all** documents in a collection.

**Syntax:**

```js
db.<collection_name>.find()
```

**Example:**

```js
db.students.find()
```

**Output:**

```text
[
  {
    _id: ObjectId('6b191311d1c87ce3d8d3457f'),
    name: 'jasna',
    age: 26,
    position: 'trainee'
  },
  {
    _id: ObjectId('6b1928b8d1c87ce3d8d34580'),
    name: 'fathim',
    age: 25,
    position: 'employee'
  },
  {
    _id: ObjectId('6b1928b8d1c87ce3d8d34581'),
    name: 'junaid',
    age: 27,
    position: 'apprentice'
  }
]
```

> MongoDB automatically adds an `_id` field to every document if you don't provide one.

#### find() with a condition

To get only the documents you want, pass a **condition** (also called a filter) inside `find()`.

**Syntax:**

```js
db.<collection_name>.find({ field: value })
```

**Find by name**

```js
db.students.find({ name: 'jasna' })
```

**Output:**

```text
[
  {
    _id: ObjectId('6b191311d1c87ce3d8d3457f'),
    name: 'jasna',
    age: 26,
    position: 'trainee'
  }
]
```

Displays only the documents where `name` is `jasna`.

**Find by age**

```js
db.students.find({ age: 25 })
```

**Output:**

```text
[
  {
    _id: ObjectId('6b1928b8d1c87ce3d8d34580'),
    name: 'fathim',
    age: 25,
    position: 'employee'
  }
]
```

Displays only the documents where `age` is `25`.

**Find by name AND age**

```js
db.students.find({ name: 'jasna', age: 26 })
```

**Output:**

```text
[
  {
    _id: ObjectId('6b191311d1c87ce3d8d3457f'),
    name: 'jasna',
    age: 26,
    position: 'trainee'
  }
]
```

When you write more than one condition inside the same `{ }`, a document must match **all** of them (AND).

**When nothing matches**

```js
db.students.find({ name: 'jasna', age: 30 })
```

If no document matches, MongoDB returns an empty result.

> **Note:** String values are case-sensitive. `find({ name: 'Jasna' })` will not match a document saved as `'jasna'`.

#### findOne()

Returns only the **first** document that matches the condition. If no condition is given, it returns the first document in the collection. Unlike `find()`, it returns a single document, not a list.

**Syntax:**

```js
db.<collection_name>.findOne({ field: value })
```

**Get the first document**

```js
db.students.findOne()
```

**Output:**

```text
{
  _id: ObjectId('6b191311d1c87ce3d8d3457f'),
  name: 'jasna',
  age: 26,
  position: 'trainee'
}
```

**Find one by condition**

```js
db.students.findOne({ name: 'fathim' })
```

**Output:**

```text
{
  _id: ObjectId('6b1928b8d1c87ce3d8d34580'),
  name: 'fathim',
  age: 25,
  position: 'employee'
}
```

**Find one by name AND age**

```js
db.students.findOne({ name: 'junaid', age: 27 })
```

**Output:**

```text
{
  _id: ObjectId('6b1928b8d1c87ce3d8d34581'),
  name: 'junaid',
  age: 27,
  position: 'apprentice'
}
```

**When more than one document matches**

If several documents match, only the first one is returned:

```js
db.students.findOne({ age: { $gte: 25 } })
```

Even though all three students match, only one document is shown.

**When nothing matches**

```js
db.students.findOne({ name: 'rahul' })
```

**Output:**

```text
null
```

**Find by `_id`**

`findOne()` is often used with `_id`, since it is unique:

```js
db.students.findOne({ _id: ObjectId('6b191311d1c87ce3d8d3457f') })
```

Replace the `ObjectId` with a real `_id` from your own data.

#### find() vs findOne()

`find()` returns all matching documents as a list (inside `[ ]`). `findOne()` returns only the first matching document as a single object (inside `{ }`), or `null` if nothing matches.

| Feature | `find()` | `findOne()` |
|---------|----------|-------------|
| Returns | All matching documents | Only the first matching document |
| Result type | A list of documents | A single document |
| No match | Empty result | `null` |
| Best used for | Getting many records | Getting one record, such as a user by email or `_id` |

#### countDocuments()

Counts how many documents are in a collection, or how many match a condition. It returns a number instead of the documents.

**Syntax:**

```js
db.<collection_name>.countDocuments({ condition })
```

**Count all documents**

```js
db.students.countDocuments()
```

**Output:**

```text
3
```

**Count with a condition**

```js
db.students.countDocuments({ age: 26 })
```

**Output:**

```text
1
```

---

### Update

Update operations change existing documents. We use the `$set` operator to change only the fields we name, and the other fields stay as they are.

#### updateOne()

Updates only the **first** document that matches the condition.

**Syntax:**

```js
db.<collection_name>.updateOne({ condition }, { $set: { field: newValue } })
```

**Example:**

```js
db.students.updateOne(
  { name: 'jasna' },
  { $set: { position: 'teamlead' } }
)
```

**Output:**

```text
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 1,
  upsertedCount: 0
}
```

* `matchedCount` is how many documents matched the condition.
* `modifiedCount` is how many documents were actually changed.

**Update using `_id`**

```js
db.students.updateOne(
  { _id: ObjectId('6b191311d1c87ce3d8d3457f') },
  { $set: { position: 'teamlead' } }
)
```

Replace the `ObjectId` with a real `_id` from your own data.

#### updateMany()

Updates **all** documents that match the condition.

**Syntax:**

```js
db.<collection_name>.updateMany({ condition }, { $set: { field: newValue } })
```

**Example:**

```js
db.students.updateMany(
  { position: 'trainee' },
  { $set: { position: 'employee' } }
)
```

**Output:**

```text
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 2,
  modifiedCount: 2,
  upsertedCount: 0
}
```

Every student whose position is `trainee` is changed to `employee`.

| Method | Updates | Use when |
|--------|---------|----------|
| `updateOne()` | First matching document | Changing one specific record |
| `updateMany()` | All matching documents | Changing a group of records |

> **Note:** `$set` tells MongoDB to change only the named field. Without an update operator like `$set`, `updateOne()` gives an error.

---

### Delete

Delete operations remove documents from a collection. Deleted documents cannot be recovered, so check your condition before running these.

#### deleteOne()

Deletes only the **first** document that matches the condition.

**Syntax:**

```js
db.<collection_name>.deleteOne({ condition })
```

**Example:**

```js
db.students.deleteOne({ name: 'junaid' })
```

**Output:**

```text
{ acknowledged: true, deletedCount: 1 }
```

**Delete using `_id`**

```js
db.students.deleteOne({
  _id: ObjectId('6b1928b8d1c87ce3d8d34583')
})
```

Deletes only the document with that `_id`. Replace the `ObjectId` with a real `_id` from your own data.

#### deleteMany()

Deletes **all** documents that match the condition.

**Syntax:**

```js
db.<collection_name>.deleteMany({ condition })
```

**Example:**

```js
db.students.deleteMany({ age: 28 })
```

**Output:**

```text
{ acknowledged: true, deletedCount: 2 }
```

`deletedCount` shows how many documents were removed. It is `0` if nothing matched.

| Method | Deletes | Use when |
|--------|---------|----------|
| `deleteOne()` | First matching document | Removing one specific record |
| `deleteMany()` | All matching documents | Removing a group of records |

> **Warning:** `db.students.deleteMany({})` with an empty condition deletes **all** documents in the collection. The collection itself stays, but it will be empty.

### CRUD Summary

| Operation | Method | What it does |
|-----------|--------|--------------|
| Create | `insertOne()` | Adds one document |
| Create | `insertMany()` | Adds many documents |
| Read | `find()` | Gets all matching documents |
| Read | `findOne()` | Gets the first matching document |
| Update | `updateOne()` | Changes the first matching document |
| Update | `updateMany()` | Changes all matching documents |
| Delete | `deleteOne()` | Removes the first matching document |
| Delete | `deleteMany()` | Removes all matching documents |

---

## Operators

Operators are special keywords that start with `$`. They let us write conditions inside `find()`, `updateMany()`, `deleteMany()` and other commands.

The examples below use this sample data. The first line clears the collection, so use it only on practice data.

```js
db.students.deleteMany({})

db.students.insertMany([
  { name: 'jasna', age: 26, position: 'trainee' },
  { name: 'fathim', age: 25, position: 'employee' },
  { name: 'junaid', age: 27, position: 'apprentice' }
])
```

> The `_id` field is not shown in the outputs below, to keep the examples short.

### Comparison Operators

Comparison operators compare a field with a value.

| Operator | Meaning |
|----------|---------|
| `$gt` | Greater than |
| `$lt` | Less than |
| `$gte` | Greater than or equal to |
| `$lte` | Less than or equal to |
| `$ne` | Not equal to |
| `$in` | Matches any value in a list |
| `$nin` | Matches none of the values in a list |

**Syntax:**

```js
db.<collection_name>.find({ field: { $operator: value } })
```

#### `$gt` (greater than)

Displays documents where the age is greater than 26.

```js
db.students.find({ age: { $gt: 26 } })
```

**Output:**

```text
[ { name: 'junaid', age: 27, position: 'apprentice' } ]
```

#### `$lt` (less than)

Displays documents where the age is less than 26.

```js
db.students.find({ age: { $lt: 26 } })
```

**Output:**

```text
[ { name: 'fathim', age: 25, position: 'employee' } ]
```

#### `$gte` (greater than or equal to)

Displays documents where the age is 26 or more.

```js
db.students.find({ age: { $gte: 26 } })
```

**Output:**

```text
[
  { name: 'jasna', age: 26, position: 'trainee' },
  { name: 'junaid', age: 27, position: 'apprentice' }
]
```

#### `$lte` (less than or equal to)

Displays documents where the age is 25 or less.

```js
db.students.find({ age: { $lte: 25 } })
```

**Output:**

```text
[ { name: 'fathim', age: 25, position: 'employee' } ]
```

#### `$ne` (not equal to)

Displays all documents where the name is not `fathim`.

```js
db.students.find({ name: { $ne: 'fathim' } })
```

**Output:**

```text
[
  { name: 'jasna', age: 26, position: 'trainee' },
  { name: 'junaid', age: 27, position: 'apprentice' }
]
```

#### `$in` (matches any value in a list)

Displays documents whose name is either `jasna` or `junaid`.

```js
db.students.find({ name: { $in: ['jasna', 'junaid'] } })
```

**Output:**

```text
[
  { name: 'jasna', age: 26, position: 'trainee' },
  { name: 'junaid', age: 27, position: 'apprentice' }
]
```

#### `$nin` (matches none of the values in a list)

Displays documents whose name is neither `jasna` nor `junaid`.

```js
db.students.find({ name: { $nin: ['jasna', 'junaid'] } })
```

**Output:**

```text
[ { name: 'fathim', age: 25, position: 'employee' } ]
```

> **Tip:** You can use two operators on the same field to get a range. For example, `find({ age: { $gte: 25, $lte: 26 } })` shows ages from 25 to 26.

---

### Logical Operators

Logical operators combine more than one condition. `$and`, `$or` and `$nor` take an **array** `[ ]` of conditions.

| Operator | Meaning |
|----------|---------|
| `$and` | All conditions must be true |
| `$or` | At least one condition must be true |
| `$nor` | None of the conditions can be true |
| `$not` | Reverses a condition on one field |

#### `$and`

Displays documents where **all** conditions are true.

**Syntax:**

```js
db.<collection_name>.find({ $and: [ { condition1 }, { condition2 } ] })
```

**Example:**

```js
db.students.find({
  $and: [
    { age: { $gte: 25 } },
    { position: 'employee' }
  ]
})
```

**Output:**

```text
[ { name: 'fathim', age: 25, position: 'employee' } ]
```

Only `fathim` is aged 25 or more **and** an employee.

#### `$or`

Displays documents where **at least one** condition is true.

```js
db.students.find({
  $or: [
    { age: { $gte: 27 } },
    { position: 'trainee' }
  ]
})
```

**Output:**

```text
[
  { name: 'jasna', age: 26, position: 'trainee' },
  { name: 'junaid', age: 27, position: 'apprentice' }
]
```

`jasna` matches because she is a trainee, and `junaid` matches because he is aged 27 or more.

#### `$nor`

Displays documents where **none** of the conditions are true. It is the opposite of `$or`.

```js
db.students.find({
  $nor: [
    { age: { $gte: 27 } },
    { position: 'trainee' }
  ]
})
```

**Output:**

```text
[ { name: 'fathim', age: 25, position: 'employee' } ]
```

Only `fathim` is not aged 27 or more and not a trainee.

#### `$not`

Displays documents where the condition on a field is **not** true.

```js
db.students.find({ age: { $not: { $gte: 26 } } })
```

**Output:**

```text
[ { name: 'fathim', age: 25, position: 'employee' } ]
```

Shows students whose age is not 26 or more. This also matches documents that have no `age` field.

| Operator | Result |
|----------|--------|
| `$and` | Document matches **all** conditions |
| `$or` | Document matches **any one** condition |
| `$nor` | Document matches **no** condition |
| `$not` | Document does **not** match the condition |

> **Note:** Writing several conditions in one `{ }`, like `find({ name: 'jasna', age: 26 })`, already works as AND. Use `$and` when you need to repeat the same field or want to be more explicit.

---

### Regular Expressions

A regular expression (regex) matches text patterns. In MongoDB it is used to search strings, such as names that start or end with certain letters.

| Symbol | Meaning |
|--------|---------|
| `^` | Start of the text |
| `$` | End of the text |

#### Starting with a letter

Displays documents where the name **starts with** `j`.

**Syntax:**

```js
db.<collection_name>.find({ field: /^text/ })
```

**Example:**

```js
db.students.find({ name: /^j/ })
```

**Output:**

```text
[
  { name: 'jasna', age: 26, position: 'trainee' },
  { name: 'junaid', age: 27, position: 'apprentice' }
]
```

#### Ending with a letter

Displays documents where the name **ends with** `m`.

**Syntax:**

```js
db.<collection_name>.find({ field: /text$/ })
```

**Example:**

```js
db.students.find({ name: /m$/ })
```

**Output:**

```text
[ { name: 'fathim', age: 25, position: 'employee' } ]
```

#### Using `$regex`

The same search can be written with the `$regex` operator:

```js
db.students.find({ name: { $regex: '^j' } })
db.students.find({ name: { $regex: 'm$' } })
```

#### Ignore uppercase and lowercase

Regex is **case-sensitive** by default. Add `i` to ignore case:

```js
db.students.find({ name: /^J/i })
```

This matches `jasna` and `junaid`. Without `i`, `/^J/` would match nothing.

#### Count with a regular expression

```js
db.students.countDocuments({ name: /^j/ })
```

**Output:**

```text
2
```

| Pattern | Matches names that |
|---------|--------------------|
| `/^j/` | Start with `j` |
| `/m$/` | End with `m` |
| `/as/` | Contain `as` anywhere |
| `/^J/i` | Start with `j` or `J` |

### Operators Summary

| Type | Operators |
|------|-----------|
| Comparison | `$gt`, `$lt`, `$gte`, `$lte`, `$ne`, `$in`, `$nin` |
| Logical | `$and`, `$or`, `$nor`, `$not` |
| Regular expression | `/^text/` (starts with), `/text$/` (ends with), `$regex` |

---

## Sort, Limit and Skip

These methods are added after `find()` to control how results are shown. The examples use the same sample data as the Operators section.

### sort()

Sorts documents by a field. Use `1` for ascending order and `-1` for descending order.

**Ascending (A to Z)**

```js
db.students.find().sort({ name: 1 })
```

**Output:**

```text
[
  { name: 'fathim', age: 25, position: 'employee' },
  { name: 'jasna', age: 26, position: 'trainee' },
  { name: 'junaid', age: 27, position: 'apprentice' }
]
```

**Descending (Z to A)**

```js
db.students.find().sort({ name: -1 })
```

**Output:**

```text
[
  { name: 'junaid', age: 27, position: 'apprentice' },
  { name: 'jasna', age: 26, position: 'trainee' },
  { name: 'fathim', age: 25, position: 'employee' }
]
```

> Sorting is case-sensitive by default, so uppercase names come before lowercase ones.

### limit()

Shows only the first given number of documents.

```js
db.students.find().limit(1)
```

**Output:**

```text
[ { name: 'jasna', age: 26, position: 'trainee' } ]
```

### skip()

Skips the given number of documents from the start. It is often used with `limit()` for pagination.

```js
db.students.find().sort({ age: 1 }).skip(1).limit(1)
```

**Output:**

```text
[ { name: 'jasna', age: 26, position: 'trainee' } ]
```

Sorts by age, skips the youngest student, and shows the next one.

### Find the oldest student

```js
db.students.find().sort({ age: -1 }).limit(1)
```

**Output:**

```text
[ { name: 'junaid', age: 27, position: 'apprentice' } ]
```

Sorts students by age in descending order and shows only the first document.

| Method | Purpose |
|--------|---------|
| `sort({ field: 1 })` | Ascending order |
| `sort({ field: -1 })` | Descending order |
| `limit(n)` | Show only `n` documents |
| `skip(n)` | Skip the first `n` documents |

---

## Projection

Projection chooses which fields to show. It is the **second** argument of `find()`.

**Syntax:**

```js
db.<collection_name>.find({ condition }, { field: true })
```

### Show specific fields

```js
db.students.find({}, { name: true })
```

**Output:**

```text
[
  { _id: ObjectId('...'), name: 'jasna' },
  { _id: ObjectId('...'), name: 'fathim' },
  { _id: ObjectId('...'), name: 'junaid' }
]
```

The `_id` field is shown by default.

### Show multiple fields

```js
db.students.find({}, { name: true, age: true })
```

### Hide `_id`

```js
db.students.find({}, { _id: false, name: true })
```

**Output:**

```text
[ { name: 'jasna' }, { name: 'fathim' }, { name: 'junaid' } ]
```

> `true` and `false` can also be written as `1` and `0`. Apart from `_id`, do not mix show and hide in the same projection.

---

## Indexes

An index makes searching and sorting on a field faster, like the index of a book.

### createIndex()

Creates an index on a field. `1` means ascending order (`-1` means descending).

```js
db.students.createIndex({ age: 1 })
```

**Output:**

```text
age_1
```

### getIndexes()

Displays all indexes on the collection, including the default `_id` index.

```js
db.students.getIndexes()
```

**Output:**

```text
[
  { v: 2, key: { _id: 1 }, name: '_id_' },
  { v: 2, key: { age: 1 }, name: 'age_1' }
]
```

### dropIndex()

Deletes an index by its name. This removes the index created on the `age` field.

```js
db.students.dropIndex('age_1')
```

**Output:**

```text
{ nIndexesWas: 2, ok: 1 }
```

---

## Aggregation Pipeline

The aggregation pipeline processes documents through a series of **stages**. The output of one stage becomes the input of the next.

| Stage | Purpose |
|-------|---------|
| `$match` | Filters documents (like `find`) |
| `$group` | Groups documents and calculates values |
| `$sort` | Sorts the results |
| `$project` | Chooses which fields to show |

**Syntax:**

```js
db.<collection_name>.aggregate([ { stage1 }, { stage2 } ])
```

### Example 1: filter, sort and choose fields

```js
db.students.aggregate([
  { $match: { age: { $gte: 26 } } },
  { $sort: { age: -1 } },
  { $project: { _id: 0, name: 1, age: 1 } }
])
```

**Output:**

```text
[
  { name: 'junaid', age: 27 },
  { name: 'jasna', age: 26 }
]
```

1. `$match` keeps students aged 26 or more.
2. `$sort` orders them by age, oldest first.
3. `$project` shows only `name` and `age`.

### Example 2: count students and find the average age

```js
db.students.aggregate([
  { $group: { _id: null, totalStudents: { $sum: 1 }, averageAge: { $avg: '$age' } } }
])
```

**Output:**

```text
[ { _id: null, totalStudents: 3, averageAge: 26 } ]
```

`_id: null` puts all documents in one group. `$sum: 1` counts them, and `$avg: '$age'` calculates the average age.

---

## Summary

| Topic | Commands |
|-------|----------|
| Databases | `show dbs`, `use`, `db.dropDatabase()` |
| Collections | `show collections`, `createCollection()`, `drop()` |
| Create | `insertOne()`, `insertMany()` |
| Read | `find()`, `findOne()`, `countDocuments()` |
| Update | `updateOne()`, `updateMany()` |
| Delete | `deleteOne()`, `deleteMany()` |
| Operators | `$gt`, `$lt`, `$gte`, `$lte`, `$ne`, `$in`, `$nin`, `$and`, `$or`, `$nor`, `$not` |
| Regex | `/^text/`, `/text$/`, `$regex` |
| Sort and limit | `sort()`, `limit()`, `skip()` |
| Projection | `find({}, { field: true })` |
| Indexes | `createIndex()`, `getIndexes()`, `dropIndex()` |
| Aggregation | `$match`, `$group`, `$sort`, `$project` |

---

## Resources

* [MongoDB Official Website](https://www.mongodb.com/)
* [MongoDB Documentation](https://www.mongodb.com/docs/)
* [MongoDB Atlas](https://www.mongodb.com/atlas)
* [MongoDB Shell (mongosh) Documentation](https://www.mongodb.com/docs/mongodb-shell/)
