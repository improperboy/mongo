# HospitalDB — MongoDB Commands Reference

All commands are meant to be run in the `mongosh` shell (terminal). Start mongosh with:

```bash
mongosh
```

---

## 1. Create Database and Collections

```javascript
// Switch to (and implicitly create) the database
use HospitalDB

// Create collections explicitly
db.createCollection("patients")
db.createCollection("doctors")
db.createCollection("appointments")

// Verify
show collections
```

---

## Part A: Basic CRUD Operations

### 2. Insert at least 10 patient records

```javascript
db.patients.insertMany([
  { patient_id: "P101", name: "Rahul Sharma", age: 35, gender: "Male", city: "Delhi", contact: "9876543210", medical_history: ["Diabetes", "Hypertension"], registered_date: ISODate("2026-01-10") },
  { patient_id: "P102", name: "Priya Singh", age: 28, gender: "Female", city: "Mumbai", contact: "9876543211", medical_history: ["Asthma"], registered_date: ISODate("2026-01-12") },
  { patient_id: "P103", name: "Amit Kumar", age: 45, gender: "Male", city: "Delhi", contact: "9876543212", medical_history: ["Diabetes"], registered_date: ISODate("2026-01-15") },
  { patient_id: "P104", name: "Sneha Patel", age: 52, gender: "Female", city: "Ahmedabad", contact: "9876543213", medical_history: ["Hypertension", "Arthritis"], registered_date: ISODate("2026-02-01") },
  { patient_id: "P105", name: "Vikram Rao", age: 60, gender: "Male", city: "Bangalore", contact: "9876543214", medical_history: ["Heart Disease", "Diabetes"], registered_date: ISODate("2026-02-05") },
  { patient_id: "P106", name: "Anjali Mehta", age: 33, gender: "Female", city: "Delhi", contact: "9876543215", medical_history: [], registered_date: ISODate("2026-02-10") },
  { patient_id: "P107", name: "Karan Verma", age: 41, gender: "Male", city: "Pune", contact: "9876543216", medical_history: ["Asthma", "Diabetes"], registered_date: ISODate("2026-03-01") },
  { patient_id: "P108", name: "Divya Nair", age: 25, gender: "Female", city: "Kochi", contact: "9876543217", medical_history: [], registered_date: ISODate("2026-03-05") },
  { patient_id: "P109", name: "Manoj Joshi", age: 48, gender: "Male", city: "Mumbai", contact: "9876543218", medical_history: ["Hypertension"], registered_date: ISODate("2026-03-10") },
  { patient_id: "P110", name: "Pooja Gupta", age: 55, gender: "Female", city: "Delhi", contact: "9876543219", medical_history: ["Diabetes", "Thyroid"], registered_date: ISODate("2026-03-15") }
])
```

### 3. Insert doctor details with different specializations

```javascript
db.doctors.insertMany([
  { doctor_id: "D101", name: "Dr. Amit Verma", specialization: "Cardiology", experience: 12, consultation_fee: 800, department: "Cardiology" },
  { doctor_id: "D102", name: "Dr. Neha Kapoor", specialization: "Dermatology", experience: 8, consultation_fee: 600, department: "Dermatology" },
  { doctor_id: "D103", name: "Dr. Suresh Iyer", specialization: "Orthopedics", experience: 15, consultation_fee: 900, department: "Orthopedics" },
  { doctor_id: "D104", name: "Dr. Kavita Rao", specialization: "Pediatrics", experience: 10, consultation_fee: 500, department: "Pediatrics" },
  { doctor_id: "D105", name: "Dr. Rajesh Malhotra", specialization: "Neurology", experience: 18, consultation_fee: 1000, department: "Neurology" },
  { doctor_id: "D106", name: "Dr. Shalini Bhatt", specialization: "Endocrinology", experience: 9, consultation_fee: 700, department: "Endocrinology" },
  { doctor_id: "D107", name: "Dr. Arvind Menon", specialization: "General Medicine", experience: 5, consultation_fee: 400, department: "General Medicine" }
])
```

### 4. Update the contact number of a patient

```javascript
db.patients.updateOne(
  { patient_id: "P101" },
  { $set: { contact: "9999900000" } }
)
```

### 5. Delete cancelled appointment records

```javascript
db.appointments.deleteMany({ status: "Cancelled" })
```

### 6. Retrieve patients belonging to Delhi

```javascript
db.patients.find({ city: "Delhi" })
```

### 7. Find patients whose age is greater than 40

```javascript
db.patients.find({ age: { $gt: 40 } })
```

### 8. Display doctors having more than 10 years of experience

```javascript
db.doctors.find({ experience: { $gt: 10 } })
```

---

## Part B: Advanced Querying

### 9. Find patients suffering from Diabetes

```javascript
db.patients.find({ medical_history: "Diabetes" })
```

### 10. Retrieve appointments scheduled within a particular date range

```javascript
db.appointments.find({
  appointment_date: {
    $gte: ISODate("2026-11-01"),
    $lte: ISODate("2026-11-30")
  }
})
```

### 11. Find doctors whose consultation fee is between ₹500 and ₹1,000

```javascript
db.doctors.find({ consultation_fee: { $gte: 500, $lte: 1000 } })
```

### 12. Use $in, $nin, $and, $or and $not operators

```javascript
// $in
db.patients.find({ city: { $in: ["Delhi", "Mumbai"] } })

// $nin
db.patients.find({ city: { $nin: ["Delhi", "Mumbai"] } })

// $and
db.patients.find({ $and: [ { city: "Delhi" }, { age: { $gt: 30 } } ] })

// $or
db.patients.find({ $or: [ { city: "Delhi" }, { age: { $gt: 50 } } ] })

// $not
db.patients.find({ age: { $not: { $gt: 40 } } })
```

### 13. Search patient records using regular expressions

```javascript
// Names starting with "A"
db.patients.find({ name: { $regex: "^A", $options: "i" } })

// Names containing "sh"
db.patients.find({ name: { $regex: "sh", $options: "i" } })
```

### 14. Retrieve patients having multiple medical conditions using array operators

```javascript
// Patients with 2 or more conditions
db.patients.find({
  $expr: { $gte: [ { $size: "$medical_history" }, 2 ] }
})

// Patients having both Diabetes and Hypertension ($all)
db.patients.find({ medical_history: { $all: ["Diabetes", "Hypertension"] } })
```

---

## Part C: Aggregation Framework

### 15. Calculate the total number of patients in each city

```javascript
db.patients.aggregate([
  { $group: { _id: "$city", total_patients: { $sum: 1 } } },
  { $sort: { total_patients: -1 } }
])
```

### 16. Find the total appointments handled by each doctor

```javascript
db.appointments.aggregate([
  { $group: { _id: "$doctor_id", total_appointments: { $sum: 1 } } },
  { $sort: { total_appointments: -1 } }
])
```

### 17. Calculate total hospital revenue generated by each department

```javascript
db.appointments.aggregate([
  {
    $lookup: {
      from: "doctors",
      localField: "doctor_id",
      foreignField: "doctor_id",
      as: "doctor_info"
    }
  },
  { $unwind: "$doctor_info" },
  { $match: { status: "Completed" } },
  {
    $group: {
      _id: "$doctor_info.department",
      total_revenue: { $sum: "$consultation_fee" }
    }
  },
  { $sort: { total_revenue: -1 } }
])
```

### 18. Find the average consultation fee for each specialization

```javascript
db.doctors.aggregate([
  { $group: { _id: "$specialization", avg_fee: { $avg: "$consultation_fee" } } },
  { $sort: { avg_fee: -1 } }
])
```

### 19. Identify the most frequently diagnosed medical condition

```javascript
db.patients.aggregate([
  { $unwind: "$medical_history" },
  { $group: { _id: "$medical_history", count: { $sum: 1 } } },
  { $sort: { count: -1 } },
  { $limit: 1 }
])
```

### 20. Find the top five doctors based on the number of completed appointments

```javascript
db.appointments.aggregate([
  { $match: { status: "Completed" } },
  { $group: { _id: "$doctor_id", completed_count: { $sum: 1 } } },
  { $sort: { completed_count: -1 } },
  { $limit: 5 }
])
```

---

## Part D: Indexing and Performance Optimization

### 21. Create an index on patient_id

```javascript
db.patients.createIndex({ patient_id: 1 })
```

### 22. Create a compound index on doctor_id and appointment_date

```javascript
db.appointments.createIndex({ doctor_id: 1, appointment_date: 1 })
```

### 23. Execute queries using explain("executionStats")

```javascript
db.patients.find({ patient_id: "P101" }).explain("executionStats")
```

### 24. Compare COLLSCAN and IXSCAN

```javascript
// Before index (or on a non-indexed field) -> look for stage: "COLLSCAN"
db.patients.find({ name: "Rahul Sharma" }).explain("executionStats")

// After index on patient_id -> look for stage: "IXSCAN"
db.patients.find({ patient_id: "P101" }).explain("executionStats")
```

### 25. Identify slow queries and optimize them using suitable indexes

```javascript
// Enable profiling to capture slow queries (threshold in ms)
db.setProfilingLevel(1, { slowms: 100 })

// View slow queries logged in the system profile collection
db.system.profile.find().sort({ millis: -1 }).limit(5)

// Example: optimize a slow query on appointment_date by creating an index
db.appointments.createIndex({ appointment_date: 1 })

// Re-check with explain to confirm IXSCAN is now used
db.appointments.find({ appointment_date: ISODate("2026-11-20") }).explain("executionStats")
```

### 26. Implement a covered query for retrieving patient information

```javascript
// Create an index covering exactly the fields queried and projected
db.patients.createIndex({ patient_id: 1, name: 1, city: 1 })

// Covered query: query filter + projection use only indexed fields, _id excluded
db.patients.find(
  { patient_id: "P101" },
  { _id: 0, patient_id: 1, name: 1, city: 1 }
).explain("executionStats")
// In executionStats, totalDocsExamined should be 0 for a true covered query
```

---

## Part E: Advanced MongoDB Concepts

### 27. Implement a text index to search patient medical records

```javascript
// Create a text index (e.g., on name field, or add a notes field for richer text search)
db.patients.createIndex({ name: "text" })

// Search using the text index
db.patients.find({ $text: { $search: "Rahul" } })
```

### 28. Demonstrate $lookup to combine patient and appointment collections

```javascript
db.appointments.aggregate([
  {
    $lookup: {
      from: "patients",
      localField: "patient_id",
      foreignField: "patient_id",
      as: "patient_info"
    }
  },
  { $unwind: "$patient_info" },
  {
    $project: {
      appointment_id: 1,
      appointment_date: 1,
      status: 1,
      "patient_info.name": 1,
      "patient_info.city": 1
    }
  }
])
```

### 29. Implement transactions for appointment booking and payment processing

```javascript
const session = db.getMongo().startSession()
const appointmentsColl = session.getDatabase("HospitalDB").appointments
const patientsColl = session.getDatabase("HospitalDB").patients

session.startTransaction()
try {
  appointmentsColl.insertOne({
    appointment_id: "A111",
    patient_id: "P101",
    doctor_id: "D101",
    appointment_date: ISODate("2026-12-01"),
    status: "Scheduled",
    consultation_fee: 800
  })

  // Example of a related update within the same transaction (e.g., marking payment processed)
  patientsColl.updateOne(
    { patient_id: "P101" },
    { $set: { last_appointment: "A111" } }
  )

  session.commitTransaction()
  print("Transaction committed successfully")
} catch (error) {
  session.abortTransaction()
  print("Transaction aborted: " + error)
} finally {
  session.endSession()
}
```

### 30. Demonstrate replica set configuration and examine primary-secondary replication

```bash
# Start three mongod instances on different ports/dbpaths (run in separate terminals)
mongod --port 27017 --dbpath /data/rs0-0 --replSet rs0
mongod --port 27018 --dbpath /data/rs0-1 --replSet rs0
mongod --port 27019 --dbpath /data/rs0-2 --replSet rs0
```

```javascript
// Connect to one instance (e.g., port 27017) and initiate the replica set
rs.initiate({
  _id: "rs0",
  members: [
    { _id: 0, host: "localhost:27017" },
    { _id: 1, host: "localhost:27018" },
    { _id: 2, host: "localhost:27019" }
  ]
})

// Check replica set status
rs.status()

// Identify which node is PRIMARY / SECONDARY
db.hello()
```

### 31. Explain sharding for handling large volumes of hospital records

```javascript
// -- Conceptual/setup commands (run against a configured sharded cluster: config servers + mongos) --

// Enable sharding on the database (run on mongos)
sh.enableSharding("HospitalDB")

// Shard the appointments collection using appointment_date as the shard key
sh.shardCollection("HospitalDB.appointments", { appointment_date: 1 })

// Check sharding status
sh.status()
```

**Explanation:** Sharding distributes data across multiple servers (shards) using a shard key. For a hospital system with millions of appointment/patient records, this lets MongoDB horizontally scale reads/writes and avoid a single server becoming a bottleneck, while a `mongos` router directs each query to the correct shard(s).

### 32. Implement schema validation to ensure correct patient data

```javascript
db.runCommand({
  collMod: "patients",
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["patient_id", "name", "age", "gender", "city", "contact"],
      properties: {
        patient_id: { bsonType: "string", description: "must be a string and is required" },
        name: { bsonType: "string", description: "must be a string and is required" },
        age: { bsonType: "int", minimum: 0, maximum: 120, description: "must be an int between 0-120" },
        gender: { enum: ["Male", "Female", "Other"], description: "must be one of the enum values" },
        city: { bsonType: "string" },
        contact: { bsonType: "string", pattern: "^[0-9]{10}$", description: "must be a 10-digit number" },
        medical_history: { bsonType: "array", items: { bsonType: "string" } }
      }
    }
  },
  validationLevel: "strict",
  validationAction: "error"
})
```

### 33. Use change streams to monitor new appointment registrations

```javascript
// Open a change stream on the appointments collection (run in mongosh, keep session open)
const changeStream = db.appointments.watch([
  { $match: { operationType: "insert" } }
])

// Listen for changes (blocks until Ctrl+C)
while (!changeStream.isExhausted()) {
  if (changeStream.hasNext()) {
    let change = changeStream.next()
    printjson(change)
  }
}
```

---

## Quick Reference: Running This File

- All `javascript` blocks above are meant to be pasted directly into an open `mongosh` session.
- The `bash` blocks (Part E, Q30) are run in a regular terminal, not inside mongosh.
- Run commands top-to-bottom within each section since later steps (e.g., indexing, aggregation) assume the data from earlier inserts exists.
