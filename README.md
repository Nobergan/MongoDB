# 🍃 MongoDB Cheat Sheet

A comprehensive collection of commonly used MongoDB commands, structured for quick reference.

---

## 📂 Database & Collection Operations

| Action | Command |
| :--- | :--- |
| **Create / Connect to DB** | `use my_test_db` |
| **Delete collection (users)** | `db.users.drop()` |

---

## ➕ Inserting Records (Create)

- **Single record:**
  ```javascript
  db.users.insertOne({name: "Vladislav", age: 25})
  ```
- **Multiple records:**
  ```javascript
  db.users.insertMany([
      {name: "Max", age: 4},
      {name: "Dasha", age: 64},
      {name: "Kolya", age: 27},
  ])
  ```

---

## 🔍 Finding Records (Read)

### Basic Search
- **All records:** `db.users.find()`
- **By field value:** `db.users.find({ gender: "female" })`
- **By multiple fields:** `db.users.find({ gender: "female", rating: 2 })`
- **By ID (ObjectId):** `db.users.find({ _id: ObjectId("6952ea6204c1b174da0a521a") })`

### Projection (Selecting specific fields)
Shows only `name` and `age`, hiding `_id`:
```javascript
db.users.find(
    { gender: "female", rating: 2 },
    { name: 1, age: 1, _id: 0 }
)
// 1 === show (true), 0 === hide (false)
```

---

## ⚖️ Comparison & Logical Operators

### Logical Operators ($or, $and)
- **OR ($or):**
  ```javascript
  db.users.find({
      $or: [ {rating: 2}, {rating: 4}, {age: 25} ]
  })
  ```
- **AND ($and):**
  ```javascript
  db.users.find({
      $and: [ {gender: 'female'}, {rating: 2} ]
  })
  ```

### Comparison Operators
| Operator | Description | Example |
| :--- | :--- | :--- |
| **$gt** | Greater than | `db.users.find({rating: {$gt: 2}})` |
| **$gte** | Greater than or equal | `db.users.find({rating: {$gte: 2}})` |
| **$lt** | Less than | `db.users.find({rating: {$lt: 4}})` |
| **$lte** | Less than or equal | `db.users.find({rating: {$lte: 4}})` |
| **$ne** | Not equal | `db.users.find({rating: {$ne: 4}})` |
| **$eq** | Equal | `db.users.find({rating: {$eq: 4}})` |

### Inclusion Operators ($in, $nin)
- **Included in list:** `db.users.find({studying: {$in: ['node', 'html']}})`
- **Not included in list:** `db.users.find({studying: {$nin: ['node', 'html']}})`

---

## 📝 String Pattern Search (Regex)

- **Starts with 'a'** (case-insensitive): `db.users.find({name:/^a/i})`
- **Ends with 'a'**: `db.users.find({name:/a$/i})`
- **Contains 'l'**: `db.users.find({name:/.*l.*/i})`
- **Third letter is 't'**: `db.users.find({name:/.{2}t/i})`
- **Starts with 'k' and ends with 'a'**: `db.users.find({name:/^k.*a$/i})`

---

## 🔢 Sorting & Pagination

- **Ascending (1):** `db.users.find().sort({rating: 1})`
- **Descending (-1):** `db.users.find().sort({rating: -1})`
- **Sorting by multiple fields:** `db.users.find().sort({rating: -1, age: -1})`
- **Pagination (Skip & Limit):**
  ```javascript
  // Skip first 1, show next 2
  db.users.find().sort({rating: 1}).skip(1).limit(2)
  ```

---

## 🔄 Updating Records (Update)

- **Update one record:**
  ```javascript
  db.users.updateOne(
      { _id: ObjectId('6952ea6204c1b174da0a5215') },
      { $set: { gender: 'animal' } }
  )
  ```
- **Update multiple records:**
  ```javascript
  db.users.updateMany(
      { gender: "male" },
      { $set: { gender: 'animal' } }
  )
  ```
- **Add new field:** `{$set: {status: true}}`
- **Delete field:** `{$unset: {status: 1}}`

---

## 🗑 Deleting Records (Delete)

- **Single record by ID:**
  ```javascript
  db.users.deleteOne({_id: ObjectId('6952ea6204c1b174da0a5215')})
  ```
- **Multiple records by ID list:**
  ```javascript
  db.users.deleteMany({
      _id: { $in: [ ObjectId("..."), ObjectId("...") ] }
  })
  ```

---

## 📊 Aggregation Framework

Aggregation allows for grouping data and performing calculations.

### Grouping & Statistics
```javascript
db.teacher.aggregate([
    {
        $group: {
            _id: '$lesson',             // Group by the 'lesson' field
            lessonCount: {$sum: 1},      // Count of records
            minSalary: {$min: '$payment'},
            maxSalary: {$max: '$payment'},
            avgSalary: {$avg: '$payment'},
            sumOfSalary: {$sum: '$payment'}
        }
    }
])
```

### Aggregation Pipeline (Group, Sort, Project)
```javascript
db.teacher.aggregate([
    { $group: { _id: '$lesson', lessonCount: { $sum: 1 } } },
    { $sort: { lessonCount: -1 } },
    { $addFields: { lesson: '$_id' } }, // Add 'lesson' field with value from _id
    { $project: { _id: 0 } }            // Hide _id
])
```

### Joining Collections ($lookup)
```javascript
db.teacher.aggregate([
    {
        $lookup: {
            from: 'students',           // Collection to join with
            localField: 'class_curator', // Field in 'teacher'
            foreignField: 'class',       // Field in 'students'
            as: 'myStudents'             // Name of the resulting array field
        }
    },
    { $sort: { class_curator: 1 } },
    { $skip: 2 },
    { $limit: 2 }
])
```

### Complex Join with Deconstruction ($unwind)
```javascript
db.teacher.aggregate([
    {
        $lookup: {
            from: 'students',
            localField: 'class_curator',
            foreignField: 'class',
            as: 'myStudents'
        }
    },
    { $match: { class_curator: { $gt: 5 } } },
    { $unwind: '$myStudents' },          // Deconstruct the 'myStudents' array
    { $unwind: '$myStudents.parents' },  // Deconstruct the 'parents' array within students
    { $match: { 'myStudents.parents.profession': 'doctor' } }
])
```

---

## 📦 Working with Arrays

### Array Search
- **All matches ($all):** `db.students.find({ lessons: { $all: ['english', 'mathematics'] } })`
- **By index:** `db.students.find({'lessons.1': 'mathematics'})`
- **Find one match and get a field:** `db.students.findOne({'lessons.1': 'mathematics'}).name`
- **Slice (limit array items in result):** `db.students.find({}, {lessons: {$slice: 2}})`
- **Array size:** `db.students.find({lessons: {$size: 3}})`
- **Contains element:** `db.students.find({parents: 'Igor'})`

### Array Updates
- **Add element ($push):** `db.students.updateOne({_id:...}, {$push: {lessons: 'test'}})`
- **Remove element ($pull):** `{$pull: {lessons: 'test'}}`
- **Remove by index:**
  1. `{$unset: {'lessons.1': 1}}` // sets element to null
  2. `{$pull: {lessons: null}}`    // removes the null element
- **Remove last ($pop: 1) or first ($pop: -1):** `{$pop: {lessons: 1}}`
- **Unique add ($addToSet):** `{$addToSet: {lessons: 'test'}}` (prevents duplicates)
- **Update all elements:** `{$set: {'lessons.$[]': 'test'}}`
- **Update specific elements (arrayFilters):**
  ```javascript
  db.students.updateOne(
      { _id: ObjectId('...') },
      { $set: { 'lessons.$[item]': 'changed' } },
      { arrayFilters: [{ item: 'test' }] }
  )
  ```

### Field Existence
- **Does not exist or null:** `db.users.find({parents: {$exists: 0}})`
- **Exists:** `{$exists: 1}`

---

## 🧪 Example: Filter by Array Length
```javascript
db.students.aggregate([
    { $addFields: { lessonsCount: {$size: '$lessons'} } },
    { $match: { lessonsCount: { $lt: 4 } } },
    { $sort: { lessonsCount: -1 } },
    { $project: { lessonsCount: 0 } }
])
```
