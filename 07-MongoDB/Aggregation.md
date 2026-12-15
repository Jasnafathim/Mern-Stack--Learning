# **Aggregation Pipeline in MongoDB**

Aggregation Pipeline in MongoDB is used to process documents, filter data, group data, perform calculations, and return meaningful results.

It works through multiple stages. Each stage takes the output of the previous stage and processes it.

```bash
db.collection.aggregate([
    { stage1 },
    { stage2 },
    { stage3 }
]);
```
## Stages of Aggregation Pipeline in MongoDB

Aggregation Pipeline consists of multiple stages. Each stage performs a specific operation on documents and passes its output to the next stage.

Example

Select your database

```bash
use school
```
Insert student documents

```bash
db.students.insertMany([
    {
        name: "Jasna",
        age: 26,
        course: "MERN",
        marks: 85,
        skills: ["HTML", "JavaScript", "Nodejs"]
    },
    {
        name: "Ali",
        age: 24,
        course: "MERN",
        marks: 90,
        skills: ["HTML", "CSS", "React"]
    },
    {
        name: "Binu",
        age: 25,
        course: "Python",
        marks: 75,
        skills: ["Python", "Django"]
    },
    {
        name: "Ciya",
        age: 23,
        course: "Python",
        marks: 80,
        skills: ["Python", "SQL"]
    },
    {
        name: "Dennis",
        age: 27,
        course: "MERN",
        marks: 95,
        skills: ["MongoDB", "Express", "Nodejs"]
    }
]);
```
Check inserted documents

```bash
db.students.find()
```
