ali haider, ruqia, maisam, manizha


# WAD lecture Cheat Sheet:  10 December 
-**Students Name:
-**1. Ruqia Rasooli   -roll# 055
-**2. Ali Haider Reza - roll# 050

## Chapter 14: Working with Databases

### 1. Relational Databases vs Document-Oriented Databases

**Relational Databases:** Relational databases store data in tables consisting of rows and columns. They use a fixed, predefined schema and SQL (Structured Query Language) to manage data. Relationships between tables are established using primary and foreign keys, and JOIN operations are used to combine related data. Examples include MySQL and PostgreSQL.

**Document-Oriented Databases:** Document-oriented databases store data in flexible, JSON-like documents instead of tables. They support flexible schemas and can store related information together using nested documents, reducing the need for JOIN operations. They are useful when data structures change frequently. Examples include MongoDB and Firebase.

**Key difference:** Relational databases organize structured data into tables, while document databases store data in flexible, JSON-like documents.

### 2. Column Stores and Graph Stores

These are two types of NoSQL databases.

| Type         | How it stores data                              | Best suited for                                        |
|--------------|-------------------------------------------------|--------------------------------------------------------|
| Column Store | Organizes data by columns rather than rows.     | Large datasets and queries involving selected columns. |
| Graph Store  | Stores data as nodes and relationships (edges). | Highly connected data and relationship-based queries.  |

**Examples:**
- Column: Apache Cassandra.
- Graph: Neo4j.

### 3. MongoDB Query vs SQL Query

MongoDB is a document-oriented NoSQL database. It stores data in BSON (a binary representation of JSON-like documents).

| SQL      | MongoDB    |
|----------|------------|
| Database | Database   |
| Table    | Collection |
| Row      | Document   |
| Column   | Field      |
| SELECT   | find()     |

**Examples:**

Get all students:

```sql
SELECT * FROM students;
```

```javascript
db.students.find();
```

Get students older than 20:

```sql
SELECT * FROM students WHERE age > 20;
```

```javascript
db.students.find({ age: { $gt: 20 } });
```

### 4. Understanding `db.art.find()`

`db.art.find()` retrieves documents from the `art` collection.

**Basic syntax:**

```javascript
db.collection.find(condition, projection);
```

Examples:

```javascript
// Get all documents
db.art.find();

// Find art from 1889
db.art.find({ year: 1889 });

// Find art with year greater than 1900
db.art.find({ year: { $gt: 1900 } });

// Display only title and year
db.art.find({}, { title: 1, year: 1, _id: 0 });

// Sort by year (ascending)
db.art.find().sort({ year: 1 });

// Display only the first 5 results
db.art.find().limit(5);
```

**Common MongoDB operators:**

| Operator | Meaning                     |
|----------|-----------------------------|
| `$gt`    | Greater than                |
| `$lt`    | Less than                   |
| `$gte`   | Greater than or equal to    |
| `$lte`   | Less than or equal to       |
| `$ne`    | Not equal                   |
| `$in`    | Matches any value in a list |



### 5. Disadvantages of MongoDB

- **Data duplication:** The same data may be stored in multiple documents.
- **Complex relationships:** Relationships and joins can be less convenient than in relational databases.
- **Data consistency:** Flexible schemas may lead to inconsistent document structures.
- **Data integrity:** The application may need to maintain consistency between documents.
- **Not suitable for every system:** Some applications benefit more from relational structures and strict constraints.

*Note: Modern MongoDB supports transactions, including multi-document transactions.*

### 6. Mongoose

**Mongoose** is an Object Data Modeling (ODM) library for Node.js that makes working with MongoDB easier.

It provides:
- Schemas to define document structure.
- Validation to check data.
- Models to interact with collections.
- Convenient database operations.

Install Mongoose:

```bash
npm install mongoose
```

Connect to MongoDB:

```javascript
const mongoose = require('mongoose');

mongoose.connect('mongodb://127.0.0.1:27017/university')
  .then(() => console.log('Connected'))
  .catch(err => console.log(err));
```

### 7. Creating a Schema and Model

**Schema:** Defines the structure and rules of documents.

**Model:** Provides an interface to interact with a MongoDB collection.

Example:

```javascript
const studentSchema = new mongoose.Schema({
  name: {
    type: String,
    required: true
  },
  age: {
    type: Number,
    required: true
  },
  email: String
});

const Student = mongoose.model('Student', studentSchema);
```

Create and save a student:

```javascript
const student = new Student({
  name: 'Ali',
  age: 20,
  email: 'ali@example.com'
});

student.save();
```

**Remember:** Schema defines the structure; Model performs database operations.

### 8. Relationship Between UI, API, and Server

| Component | Responsibility |
|---|---|
| UI (Frontend) | Displays the website and receives user input. Uses HTML, CSS, and JavaScript. |
| API | Provides endpoints that allow the UI and server to communicate. |
| Server (Backend) | Processes requests, applies business logic, and communicates with the database. |

**How they work together:**

```text
User
  ↓
UI (Frontend)
  ↓
API Request
  ↓
Server (Backend)
  ↓
Database
  ↓
Server
  ↓
API Response (JSON)
  ↓
UI displays the result
```

**Example – Frontend request:**

```javascript
fetch('/api/students')
  .then(res => res.json())
  .then(data => console.log(data));
```

**Example – Express server route:**

```javascript
app.get('/api/students', async (req, res) => {
  const students = await Student.find();
  res.json(students);
});
```

The UI sends a request through the API. The server retrieves the students from MongoDB and sends the result back as JSON.

---

## Quick Exam Reminders

- MongoDB collection ≈ SQL table.
- MongoDB document ≈ SQL row.
- MongoDB field ≈ SQL column.
- `find()` retrieves multiple documents.
- `findOne()` retrieves one document.
- `.sort({ year: 1 })` means ascending order.
- `.sort({ year: -1 })` means descending order.
- Schema defines document structure; Model interacts with the collection.
- UI communicates with the server through an API.
