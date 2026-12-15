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

1. $match: Find students studying MERN
   
```bash
db.students.aggregate([
    {
        $match: {
            course: "MERN"
        }
    }
]);
```

2. $unwind: Separate each student's skills into individual documents

```
db.students.aggregate([
    {
        $unwind: "$skills"
    }
]);
```
For example, Jasna's skills will become three separate output documents:

```bash
{ name: "Jasna", skills: "HTML" }
{ name: "Jasna", skills: "JavaScript" }
{ name: "Jasna", skills: "Nodejs" }
```
3. $group: Group documents based on a particular field and perform calculations such as counting, sum, average, minimum and maximum.

```bash
db.students.aggregate([
    {
        $group: {
            _id: "$position",
            totalStudents: { $sum: 1 }
        }
    }
]);
```
Group by course and calculate average marks

```bash
db.students.aggregate([
    {
        $group: {
            _id: "$course",
            averageMarks: { $avg: "$marks" }
        }
    }
]);
```

Highest marks in each course

```bash
db.students.aggregate([
    {
        $group: {
            _id: "$course",
            highestMarks: { $max: "$marks" }
        }
    }
]);
```

Lowest marks in each course

```bash
db.students.aggregate([
    {
        $group: {
            _id: "$course",
            lowestMarks: { $min: "$marks" }
        }
    }
]);
```

Combining $match and $group

```bash
db.students.aggregate([
    {
        $match: {
            course: "MERN"
        }
    },
    {
        $group: {
            _id: "$course",
            totalStudents: { $sum: 1 }
        }
    }
]);
```

4. $sort: is used to arrange documents in ascending or descending order based on one or more fields.

- Ascending

```bash
db.students.aggregate([
    {
        $sort: { age: 1 }
    }
]);
```   
- Descending

```bash
db.students.aggregate([
    {
        $sort: { age: -1 }
    }
]);
```

5. $skip: is used to skip a specified number of documents from the beginning of the pipeline results.

```bash
db.students.aggregate([
  { $skip: 2 }
]);
```
Combine $skip with $sort

```bash
db.students.aggregate([
  { $sort: { marks: -1 } },
  { $skip: 2 }
]);
```

Combine $skip with $limit (Pagination)

```bash
db.students.aggregate([
  { $skip: 2 },
  { $limit: 3 }
]);
```

6. $limit: is used to restrict the number of documents returned by a pipeline.

```bash
db.students.aggregate([
  { $limit: 3 }
]);
```

Combine $sort and $limit

```bash
db.students.aggregate([
  { $sort: { marks: -1 } },
  { $limit: 3 }
]);
```
