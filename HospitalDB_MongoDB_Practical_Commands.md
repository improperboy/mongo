# HospitalDB --- Complete MongoDB Practical Commands

This practical is written for **MongoDB Shell (`mongosh`) in a
terminal**. Run the commands in order. Commands marked **OS terminal**
are run in PowerShell/CMD; all other commands are run inside `mongosh`.

> **Prerequisites:** MongoDB Server is installed and running, and
> `mongosh` is installed. The examples use a local server at
> `mongodb://127.0.0.1:27017`.
-- Chatgpt
## 0. Open MongoDB from your terminal

**PowerShell / CMD:**

``` powershell
mongosh
```

Or connect explicitly:

``` powershell
mongosh "mongodb://127.0.0.1:27017"
```

Check the server:

``` javascript
db.runCommand({ ping: 1 })
```

## 1. Create the database and collections

In MongoDB, a database is created when data is first stored in it. `use`
switches to the database; `createCollection` creates the collections
explicitly.

``` javascript
use HospitalDB

db.createCollection("patients")
db.createCollection("doctors")
db.createCollection("appointments")

show dbs
show collections
db
```

## 2. Insert sample data

### 2.1 Insert at least 10 patients

``` javascript
db.patients.insertMany([
  {
    patient_id: "P101", name: "Rahul Sharma", age: 35, gender: "Male",
    city: "Delhi", contact: "9876543210",
    medical_history: ["Diabetes", "Hypertension"],
    registered_date: ISODate("2026-01-10")
  },
  {
    patient_id: "P102", name: "Priya Singh", age: 28, gender: "Female",
    city: "Noida", contact: "9876543211",
    medical_history: ["Asthma"],
    registered_date: ISODate("2026-02-15")
  },
  {
    patient_id: "P103", name: "Amit Kumar", age: 52, gender: "Male",
    city: "Delhi", contact: "9876543212",
    medical_history: ["Diabetes", "Heart Disease"],
    registered_date: ISODate("2026-03-05")
  },
  {
    patient_id: "P104", name: "Neha Gupta", age: 45, gender: "Female",
    city: "Ghaziabad", contact: "9876543213",
    medical_history: ["Hypertension", "Thyroid"],
    registered_date: ISODate("2026-03-20")
  },
  {
    patient_id: "P105", name: "Arjun Mehta", age: 39, gender: "Male",
    city: "Delhi", contact: "9876543214",
    medical_history: ["Migraine"],
    registered_date: ISODate("2026-04-02")
  },
  {
    patient_id: "P106", name: "Sneha Verma", age: 61, gender: "Female",
    city: "Meerut", contact: "9876543215",
    medical_history: ["Diabetes", "Hypertension", "Arthritis"],
    registered_date: ISODate("2026-04-18")
  },
  {
    patient_id: "P107", name: "Vikas Yadav", age: 24, gender: "Male",
    city: "Noida", contact: "9876543216",
    medical_history: ["Asthma", "Allergy"],
    registered_date: ISODate("2026-05-09")
  },
  {
    patient_id: "P108", name: "Pooja Mishra", age: 48, gender: "Female",
    city: "Delhi", contact: "9876543217",
    medical_history: ["Hypertension", "Diabetes"],
    registered_date: ISODate("2026-05-25")
  },
  {
    patient_id: "P109", name: "Karan Malhotra", age: 42, gender: "Male",
    city: "Agra", contact: "9876543218",
    medical_history: ["Heart Disease"],
    registered_date: ISODate("2026-06-11")
  },
  {
    patient_id: "P110", name: "Ananya Jain", age: 31, gender: "Female",
    city: "Ghaziabad", contact: "9876543219",
    medical_history: ["Thyroid", "Migraine"],
    registered_date: ISODate("2026-07-01")
  }
])
```

### 2.2 Insert doctors with different specializations

``` javascript
db.doctors.insertMany([
  {
    doctor_id: "D101", name: "Dr. Amit Verma",
    specialization: "Cardiology", experience: 12,
    consultation_fee: 800, department: "Cardiology"
  },
  {
    doctor_id: "D102", name: "Dr. Neha Kapoor",
    specialization: "Neurology", experience: 8,
    consultation_fee: 700, department: "Neurology"
  },
  {
    doctor_id: "D103", name: "Dr. Rajesh Gupta",
    specialization: "General Medicine", experience: 15,
    consultation_fee: 500, department: "General Medicine"
  },
  {
    doctor_id: "D104", name: "Dr. Simran Kaur",
    specialization: "Orthopedics", experience: 11,
    consultation_fee: 1000, department: "Orthopedics"
  },
  {
    doctor_id: "D105", name: "Dr. Mohit Sinha",
    specialization: "Endocrinology", experience: 6,
    consultation_fee: 900, department: "Endocrinology"
  }
])
```

### 2.3 Insert appointments

``` javascript
db.appointments.insertMany([
  {
    appointment_id: "A101", patient_id: "P101", doctor_id: "D101",
    appointment_date: ISODate("2026-11-20T10:00:00Z"),
    status: "Completed", consultation_fee: 800
  },
  {
    appointment_id: "A102", patient_id: "P102", doctor_id: "D102",
    appointment_date: ISODate("2026-11-21T11:00:00Z"),
    status: "Completed", consultation_fee: 700
  },
  {
    appointment_id: "A103", patient_id: "P103", doctor_id: "D101",
    appointment_date: ISODate("2026-11-22T09:30:00Z"),
    status: "Completed", consultation_fee: 800
  },
  {
    appointment_id: "A104", patient_id: "P104", doctor_id: "D103",
    appointment_date: ISODate("2026-11-23T12:00:00Z"),
    status: "Cancelled", consultation_fee: 500
  },
  {
    appointment_id: "A105", patient_id: "P105", doctor_id: "D104",
    appointment_date: ISODate("2026-11-24T10:30:00Z"),
    status: "Completed", consultation_fee: 1000
  },
  {
    appointment_id: "A106", patient_id: "P106", doctor_id: "D105",
    appointment_date: ISODate("2026-11-25T14:00:00Z"),
    status: "Completed", consultation_fee: 900
  },
  {
    appointment_id: "A107", patient_id: "P107", doctor_id: "D102",
    appointment_date: ISODate("2026-11-26T15:00:00Z"),
    status: "Scheduled", consultation_fee: 700
  },
  {
    appointment_id: "A108", patient_id: "P108", doctor_id: "D103",
    appointment_date: ISODate("2026-11-27T09:00:00Z"),
    status: "Completed", consultation_fee: 500
  },
  {
    appointment_id: "A109", patient_id: "P109", doctor_id: "D101",
    appointment_date: ISODate("2026-11-28T10:00:00Z"),
    status: "Completed", consultation_fee: 800
  },
  {
    appointment_id: "A110", patient_id: "P110", doctor_id: "D104",
    appointment_date: ISODate("2026-11-29T11:30:00Z"),
    status: "Cancelled", consultation_fee: 1000
  },
  {
    appointment_id: "A111", patient_id: "P101", doctor_id: "D103",
    appointment_date: ISODate("2026-11-30T13:00:00Z"),
    status: "Scheduled", consultation_fee: 500
  },
  {
    appointment_id: "A112", patient_id: "P103", doctor_id: "D105",
    appointment_date: ISODate("2026-12-01T10:00:00Z"),
    status: "Completed", consultation_fee: 900
  }
])
```

Verify inserted records:

``` javascript
db.patients.countDocuments()
db.doctors.countDocuments()
db.appointments.countDocuments()

db.patients.find()
db.doctors.find()
db.appointments.find()
```

## Part A --- Basic CRUD operations

### 3. Update a patient's contact number

``` javascript
db.patients.updateOne(
  { patient_id: "P101" },
  { $set: { contact: "9999990001" } }
)

db.patients.findOne({ patient_id: "P101" })
```

### 4. Delete cancelled appointments

``` javascript
db.appointments.deleteMany({ status: "Cancelled" })
```

### 5. Retrieve patients belonging to Delhi

``` javascript
db.patients.find({ city: "Delhi" })
```

### 6. Find patients older than 40

``` javascript
db.patients.find({ age: { $gt: 40 } })
```

### 7. Doctors with more than 10 years of experience

``` javascript
db.doctors.find({ experience: { $gt: 10 } })
```

## Part B --- Advanced querying

### 8. Find patients suffering from Diabetes

``` javascript
db.patients.find({ medical_history: "Diabetes" })
```

### 9. Appointments within a date range

The end date below is exclusive, so this includes all of November 2026.

``` javascript
db.appointments.find({
  appointment_date: {
    $gte: ISODate("2026-11-01T00:00:00Z"),
    $lt: ISODate("2026-12-01T00:00:00Z")
  }
})
```

### 10. Doctors whose fee is between ₹500 and ₹1,000 (inclusive)

``` javascript
db.doctors.find({
  consultation_fee: { $gte: 500, $lte: 1000 }
})
```

### 11. Demonstrate query operators

**`$in` --- city is Delhi or Noida:**

``` javascript
db.patients.find({ city: { $in: ["Delhi", "Noida"] } })
```

**`$nin` --- city is neither Delhi nor Noida:**

``` javascript
db.patients.find({ city: { $nin: ["Delhi", "Noida"] } })
```

**`$and` --- age above 40 and city Delhi:**

``` javascript
db.patients.find({
  $and: [
    { age: { $gt: 40 } },
    { city: "Delhi" }
  ]
})
```

**`$or` --- city Delhi or age below 30:**

``` javascript
db.patients.find({
  $or: [
    { city: "Delhi" },
    { age: { $lt: 30 } }
  ]
})
```

**`$not` --- age is not greater than 40:**

``` javascript
db.patients.find({ age: { $not: { $gt: 40 } } })
```

### 12. Search patient records using regular expressions

Names beginning with "A", case-insensitive:

``` javascript
db.patients.find({ name: { $regex: "^A", $options: "i" } })
```

Names containing "sh":

``` javascript
db.patients.find({ name: /sh/i })
```

### 13. Patients with multiple medical conditions (array operators)

At least two conditions:

``` javascript
db.patients.find({
  $expr: { $gte: [{ $size: "$medical_history" }, 2] }
})
```

Patient has both Diabetes and Hypertension (`$all`):

``` javascript
db.patients.find({
  medical_history: { $all: ["Diabetes", "Hypertension"] }
})
```

Patient has at least one of the listed conditions (`$in`):

``` javascript
db.patients.find({
  medical_history: { $in: ["Diabetes", "Heart Disease"] }
})
```

## Part C --- Aggregation framework

### 14. Total number of patients in each city

``` javascript
db.patients.aggregate([
  {
    $group: {
      _id: "$city",
      total_patients: { $sum: 1 }
    }
  },
  { $sort: { total_patients: -1 } }
])
```

### 15. Total appointments handled by each doctor

This includes all appointment statuses:

``` javascript
db.appointments.aggregate([
  {
    $group: {
      _id: "$doctor_id",
      total_appointments: { $sum: 1 }
    }
  },
  {
    $lookup: {
      from: "doctors",
      localField: "_id",
      foreignField: "doctor_id",
      as: "doctor"
    }
  },
  { $unwind: "$doctor" },
  {
    $project: {
      _id: 0,
      doctor_id: "$_id",
      doctor_name: "$doctor.name",
      total_appointments: 1
    }
  },
  { $sort: { total_appointments: -1 } }
])
```

### 16. Total hospital revenue generated by each department

Revenue is calculated from **Completed** appointments only:

``` javascript
db.appointments.aggregate([
  { $match: { status: "Completed" } },
  {
    $lookup: {
      from: "doctors",
      localField: "doctor_id",
      foreignField: "doctor_id",
      as: "doctor"
    }
  },
  { $unwind: "$doctor" },
  {
    $group: {
      _id: "$doctor.department",
      total_revenue: { $sum: "$consultation_fee" }
    }
  },
  { $sort: { total_revenue: -1 } }
])
```

### 17. Average consultation fee for each specialization

``` javascript
db.doctors.aggregate([
  {
    $group: {
      _id: "$specialization",
      average_fee: { $avg: "$consultation_fee" }
    }
  },
  { $sort: { average_fee: -1 } }
])
```

### 18. Most frequently recorded medical condition

``` javascript
db.patients.aggregate([
  { $unwind: "$medical_history" },
  {
    $group: {
      _id: "$medical_history",
      patient_count: { $sum: 1 }
    }
  },
  { $sort: { patient_count: -1 } },
  { $limit: 1 }
])
```

### 19. Top five doctors by completed appointments

``` javascript
db.appointments.aggregate([
  { $match: { status: "Completed" } },
  {
    $group: {
      _id: "$doctor_id",
      completed_appointments: { $sum: 1 }
    }
  },
  { $sort: { completed_appointments: -1 } },
  { $limit: 5 },
  {
    $lookup: {
      from: "doctors",
      localField: "_id",
      foreignField: "doctor_id",
      as: "doctor"
    }
  },
  { $unwind: "$doctor" },
  {
    $project: {
      _id: 0,
      doctor_id: "$_id",
      doctor_name: "$doctor.name",
      completed_appointments: 1
    }
  }
])
```

## Part D --- Indexing and performance optimization

### 20. Create an index on `patient_id`

``` javascript
db.patients.createIndex({ patient_id: 1 })
db.patients.getIndexes()
```

### 21. Create a compound index on `doctor_id` and `appointment_date`

``` javascript
db.appointments.createIndex({ doctor_id: 1, appointment_date: 1 })
db.appointments.getIndexes()
```

### 22. Execute queries with `explain("executionStats")`

Before creating an index, you can inspect a query plan with:

``` javascript
db.patients.find({ city: "Delhi" }).explain("executionStats")
```

Inspect an appointment query:

``` javascript
db.appointments.find({
  doctor_id: "D101",
  appointment_date: {
    $gte: ISODate("2026-11-01T00:00:00Z"),
    $lt: ISODate("2026-12-01T00:00:00Z")
  }
}).explain("executionStats")
```

### 23. Compare `COLLSCAN` and `IXSCAN`

Run a collection scan deliberately:

``` javascript
db.patients.find({ patient_id: "P101" })
  .hint({ $natural: 1 })
  .explain("executionStats")
```

Run the indexed query:

``` javascript
db.patients.find({ patient_id: "P101" })
  .hint({ patient_id: 1 })
  .explain("executionStats")
```

-   `COLLSCAN`: MongoDB scans documents in the collection.
-   `IXSCAN`: MongoDB uses an index to locate matching documents.
-   Compare `executionStats.totalDocsExamined`, `totalKeysExamined`, and
    `executionTimeMillis`. Results depend on data size, indexes, cache,
    and server environment; a tiny sample may not show a meaningful
    speed difference.

### 24. Find and optimize slow queries

See recent operations in the database profiler (level 1 records slow
operations according to the configured threshold):

``` javascript
db.setProfilingLevel(1, { slowms: 50 })
db.getProfilingStatus()
db.system.profile.find().sort({ ts: -1 }).limit(10)
```

After testing, turn profiling off:

``` javascript
db.setProfilingLevel(0)
```

Use `explain("executionStats")` to identify collection scans and
excessive documents examined. Create an index that matches commonly
filtered/sorted fields, then re-run `explain` to compare.

Example index for city and age queries:

``` javascript
db.patients.createIndex({ city: 1, age: 1 })
db.patients.find({ city: "Delhi", age: { $gt: 40 } })
  .explain("executionStats")
```

### 25. Covered query for patient information

A covered query returns the requested fields from the index without
fetching the full document. Create an index that contains the filter and
projected fields:

``` javascript
db.patients.createIndex({
  patient_id: 1,
  name: 1,
  city: 1
})
```

Run a query that only uses indexed fields. Exclude `_id`, because it is
not in this index:

``` javascript
db.patients.find(
  { patient_id: "P101" },
  { _id: 0, patient_id: 1, name: 1, city: 1 }
).explain("executionStats")
```

A covered query should show `totalDocsExamined: 0` and an index-based
plan (often `PROJECTION_COVERED` with `IXSCAN`).

## Part E --- Advanced MongoDB concepts

### 26. Text index to search patient medical records

A collection can have only one text index, though that index can cover
multiple fields.

``` javascript
db.patients.createIndex({
  name: "text",
  medical_history: "text"
})
```

Search for the word Diabetes:

``` javascript
db.patients.find(
  { $text: { $search: "Diabetes" } },
  { score: { $meta: "textScore" }, name: 1, medical_history: 1 }
).sort({ score: { $meta: "textScore" } })
```

### 27. Use `$lookup` to combine patients and appointments

``` javascript
db.patients.aggregate([
  {
    $lookup: {
      from: "appointments",
      localField: "patient_id",
      foreignField: "patient_id",
      as: "appointments"
    }
  },
  {
    $project: {
      _id: 0,
      patient_id: 1,
      name: 1,
      appointments: 1
    }
  }
])
```

To show only patients who have at least one appointment, add:

``` javascript
db.patients.aggregate([
  {
    $lookup: {
      from: "appointments",
      localField: "patient_id",
      foreignField: "patient_id",
      as: "appointments"
    }
  },
  { $match: { "appointments.0": { $exists: true } } },
  { $project: { _id: 0, patient_id: 1, name: 1, appointments: 1 } }
])
```

### 28. Transactions for appointment booking and payment processing

**Important:** Multi-document transactions require a replica set or a
sharded cluster. They do not work on a standalone `mongod`. The
following is an example using a `payments` collection.

First, create the collection:

``` javascript
db.createCollection("payments")
```

Then run this transaction in `mongosh`:

``` javascript
const session = db.getMongo().startSession()
const sessionDB = session.getDatabase("HospitalDB")

try {
  session.startTransaction()

  sessionDB.appointments.insertOne({
    appointment_id: "A200",
    patient_id: "P101",
    doctor_id: "D101",
    appointment_date: ISODate("2026-12-05T10:00:00Z"),
    status: "Scheduled",
    consultation_fee: 800
  })

  sessionDB.payments.insertOne({
    payment_id: "PAY200",
    appointment_id: "A200",
    patient_id: "P101",
    amount: 800,
    payment_status: "Paid",
    payment_date: new Date()
  })

  session.commitTransaction()
  print("Appointment and payment saved successfully.")
} catch (error) {
  session.abortTransaction()
  print("Transaction aborted: " + error)
} finally {
  session.endSession()
}
```

Verify:

``` javascript
db.appointments.findOne({ appointment_id: "A200" })
db.payments.findOne({ payment_id: "PAY200" })
```

### 29. Configure a single-node replica set and examine replication

This section requires access to the MongoDB server configuration and a
server restart. Do this on a local practice installation, not on a
production server.

**OS terminal --- stop the MongoDB service if it is running as a Windows
service (service name may differ):**

``` powershell
net stop MongoDB
```

Edit the MongoDB configuration file (commonly
`C:\Program Files\MongoDB\Server\<version>\bin\mongod.cfg`) and add or
merge:

``` yaml
replication:
  replSetName: rs0
```

Do not create a second `replication:` section if one already exists.
Restart the service:

``` powershell
net start MongoDB
mongosh
```

**Inside `mongosh`:**

``` javascript
rs.initiate()
rs.status()
rs.conf()
db.hello()
```

A single-node replica set has only one member, so it demonstrates
replica-set mode and enables transactions/change streams, but it does
**not** demonstrate actual primary-secondary data replication.

To inspect members:

``` javascript
rs.status().members
```

For real primary-secondary replication, configure at least three
suitable MongoDB instances (commonly three voting members) with unique
`dbPath` and ports, then initiate a replica set configuration containing
their reachable hostnames. Do not copy a multi-member configuration
without adapting it to your machines/network.

### 30. Sharding for large hospital records (demonstration / explanation)

Sharding distributes a collection across multiple shard servers. A
typical architecture uses: - **Shards:** store portions of the data;
each shard is normally a replica set. - **Config servers:** store
cluster metadata. - **`mongos`:** query router used by applications and
clients.

Sharding is configured on a MongoDB cluster, not by a single ordinary
`mongosh` command on a standalone server. After setting up a sharded
cluster and connecting to its `mongos` router, example commands are:

``` javascript
sh.status()
sh.enableSharding("HospitalDB")
sh.shardCollection("HospitalDB.patients", { patient_id: "hashed" })
sh.status()
```

The shard key should be selected based on query patterns, write
distribution, cardinality, and data growth. A hashed `patient_id` is
only an illustrative example, not automatically the best production
shard key.

### 31. Schema validation for patient data

This example creates a new validated collection named
`patients_validated`. It requires patient ID, name, age, and city, and
checks their data types.

``` javascript
db.createCollection("patients_validated", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["patient_id", "name", "age", "city"],
      properties: {
        patient_id: {
          bsonType: "string",
          description: "must be a string and is required"
        },
        name: {
          bsonType: "string",
          description: "must be a string and is required"
        },
        age: {
          bsonType: ["int", "long"],
          minimum: 0,
          maximum: 120,
          description: "must be a whole number from 0 to 120"
        },
        gender: {
          bsonType: "string"
        },
        city: {
          bsonType: "string"
        },
        contact: {
          bsonType: "string"
        },
        medical_history: {
          bsonType: "array",
          items: { bsonType: "string" }
        },
        registered_date: {
          bsonType: "date"
        }
      }
    }
  },
  validationLevel: "strict",
  validationAction: "error"
})
```

Insert a valid document:

``` javascript
db.patients_validated.insertOne({
  patient_id: "PV101",
  name: "Test Patient",
  age: 30,
  gender: "Female",
  city: "Delhi",
  contact: "9999999999",
  medical_history: ["Asthma"],
  registered_date: new Date()
})
```

Try an invalid document (the insert should fail because `age` is a
string):

``` javascript
db.patients_validated.insertOne({
  patient_id: "PV102",
  name: "Invalid Patient",
  age: "thirty",
  city: "Delhi"
})
```

Inspect the collection options:

``` javascript
db.getCollectionInfos({ name: "patients_validated" })
```

### 32. Change streams to monitor new appointments

Change streams require a replica set or sharded cluster. With the local
single-node replica set configured above, open a **second terminal
window** and connect using `mongosh`.

In the second terminal:

``` powershell
mongosh
```

Then run:

``` javascript
use HospitalDB

const stream = db.appointments.watch([
  { $match: { operationType: "insert" } }
])

while (stream.hasNext()) {
  const event = stream.next()
  print("New appointment registered:")
  printjson(event.fullDocument)
}
```

Keep this shell running. In the first terminal, insert a new
appointment:

``` javascript
db.appointments.insertOne({
  appointment_id: "A300",
  patient_id: "P102",
  doctor_id: "D102",
  appointment_date: ISODate("2026-12-10T10:00:00Z"),
  status: "Scheduled",
  consultation_fee: 700
})
```

The second terminal should display the inserted appointment. Stop the
watcher with `Ctrl+C`.

## 33. Useful MongoDB terminal commands

``` javascript
show dbs
use HospitalDB
show collections

db.stats()
db.patients.stats()

db.patients.find().pretty()
db.patients.findOne({ patient_id: "P101" })

db.patients.countDocuments()
db.patients.getIndexes()

db.patients.dropIndex("patient_id_1")
```

To delete a collection (use carefully):

``` javascript
db.collectionName.drop()
```

To delete the current database (use carefully):

``` javascript
db.dropDatabase()
```

## Notes / common issues

1.  **`mongosh` is not recognized:** install MongoDB Shell and add its
    installation folder to your Windows `PATH`, then reopen the
    terminal.
2.  **Connection refused:** ensure MongoDB Server is installed and its
    service is running. On Windows, check Services or run
    `net start MongoDB` in an elevated terminal if that is your service
    name.
3.  **Database not visible in `show dbs`:** MongoDB does not persist an
    empty database. Insert data first.
4.  **Duplicate key error:** re-running `insertMany` with the same
    unique `_id` values can fail. The sample documents do not manually
    set `_id`; if you rerun the inserts, clear the sample collections
    first or use a fresh database.
5.  **Transactions / change streams:** require replica-set or
    sharded-cluster mode. A standalone MongoDB server is not sufficient.
6.  **Dates and time zones:** `ISODate(...Z)` represents UTC. Adjust
    date/time values if your practical requires local-time
    interpretation.
7.  **Sample data:** this is fictional practice data. Do not store real
    patient personal or medical information in an unsecured test
    database.

## Quick reset (deletes all practical data)

Only run this if you want to start the practical again:

``` javascript
use HospitalDB
db.dropDatabase()
```

Then repeat Sections 1 and 2.
