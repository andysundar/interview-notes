# NoSQL and Time Series Database Revision Notes

## Table of Contents
1. [NoSQL Fundamentals](#nosql-fundamentals)
2. [NoSQL Types](#nosql-types)
3. [CAP Theorem](#cap-theorem)
4. [Document Databases - MongoDB](#document-databases---mongodb)
5. [Key-Value Stores - Redis](#key-value-stores---redis)
6. [Wide Column Stores - Cassandra](#wide-column-stores---cassandra)
7. [Time Series Databases](#time-series-databases)
8. [NoSQL vs SQL](#nosql-vs-sql)
9. [Use Cases and Best Practices](#use-cases-and-best-practices)

---

## NoSQL Fundamentals

### What is NoSQL?

NoSQL (Not Only SQL) is a category of database management systems designed for:
- Large-scale data storage
- Massively parallel, high-performance data processing
- Distributed architecture
- Flexible, schema-less data models

### Key Characteristics

**Schema-less Design**
- No predefined schema required
- Flexible data models
- Easy to modify structure
- Handles semi-structured and unstructured data

**Horizontal Scalability**
- Scale out by adding more servers
- Distributed data across multiple nodes
- Built for cloud and distributed systems

**High Performance**
- Optimized for specific use cases
- Fast read/write operations
- Low latency for large datasets

**BASE Properties** (vs ACID)
- **B**asic **A**vailability
- **S**oft-state
- **E**ventual consistency

---

## NoSQL Types

```mermaid
graph TB
    A[NoSQL Databases] --> B[Document Databases]
    A --> C[Key-Value Stores]
    A --> D[Wide Column Stores]
    A --> E[Graph Databases]
    
    B --> B1[MongoDB]
    B --> B2[CouchDB]
    B --> B3[DocumentDB]
    
    C --> C1[Redis]
    C --> C2[DynamoDB]
    C --> C3[Memcached]
    
    D --> D1[Cassandra]
    D --> D2[HBase]
    D --> D3[ScyllaDB]
    
    E --> E1[Neo4j]
    E --> E2[ArangoDB]
    E --> E3[JanusGraph]
```

### Document Databases

**Structure**: Store data as documents (JSON, BSON, XML)
- Each document is self-contained
- Documents can have different structures
- Nested documents and arrays supported

**Examples**: MongoDB, CouchDB, DocumentDB

**Use Cases**:
- Content management systems
- User profiles
- Product catalogs
- Real-time analytics

### Key-Value Stores

**Structure**: Simple key-value pairs
- Values can be any data type
- Fast lookups by key
- No complex queries

**Examples**: Redis, DynamoDB, Memcached, Riak

**Use Cases**:
- Session management
- Caching
- User preferences
- Shopping carts

### Wide Column Stores

**Structure**: Column families with rows and dynamic columns
- Data organized by column families
- Each row can have different columns
- Optimized for write-heavy workloads

**Examples**: Cassandra, HBase, ScyllaDB, Bigtable

**Use Cases**:
- Time series data
- IoT sensor data
- Event logging
- Real-time analytics

### Graph Databases

**Structure**: Nodes, edges, and properties
- Optimized for relationship queries
- Efficient graph traversals
- Complex relationship modeling

**Examples**: Neo4j, ArangoDB, JanusGraph

**Use Cases**:
- Social networks
- Recommendation engines
- Fraud detection
- Knowledge graphs

---

## CAP Theorem

```mermaid
graph TB
    A[CAP Theorem] --> B[Consistency]
    A --> C[Availability]
    A --> D[Partition Tolerance]
    
    B --> B1[All nodes see same data]
    C --> C1[System remains operational]
    D --> D1[System works despite network failures]
    
    E[Choose 2 of 3] --> F[CA: Traditional RDBMS]
    E --> G[CP: MongoDB, HBase]
    E --> H[AP: Cassandra, DynamoDB]
```

### CAP Theorem Properties

**Consistency (C)**
- Every read receives the most recent write
- All nodes see the same data at the same time
- Strong consistency guarantees

**Availability (A)**
- Every request receives a response
- System remains operational
- No downtime

**Partition Tolerance (P)**
- System continues to operate despite network partitions
- Handles network failures
- Distributed system requirement

### Trade-offs

**CP Systems** (Consistency + Partition Tolerance)
- MongoDB, HBase, Redis
- Sacrifices availability during network partitions
- Ensures data consistency

**AP Systems** (Availability + Partition Tolerance)
- Cassandra, DynamoDB, CouchDB
- Sacrifices immediate consistency
- Eventual consistency model

**CA Systems** (Consistency + Availability)
- Traditional RDBMS (single node)
- Not partition tolerant
- Not suitable for distributed systems

---

## Document Databases - MongoDB

### MongoDB Architecture

```mermaid
graph TB
    A[MongoDB Cluster] --> B[Config Servers]
    A --> C[Query Routers mongos]
    A --> D[Shards]
    
    D --> D1[Shard 1 - Replica Set]
    D --> D2[Shard 2 - Replica Set]
    D --> D3[Shard 3 - Replica Set]
    
    D1 --> E1[Primary]
    D1 --> E2[Secondary 1]
    D1 --> E3[Secondary 2]
```

### Core Concepts

**Database**: Container for collections
**Collection**: Group of documents (like tables)
**Document**: BSON object (like row)
**Field**: Key-value pair (like column)

**Document Structure**
```json
{
  "_id": ObjectId("507f1f77bcf86cd799439011"),
  "name": "John Doe",
  "age": 30,
  "email": "john@example.com",
  "address": {
    "street": "123 Main St",
    "city": "New York",
    "zipcode": "10001"
  },
  "hobbies": ["reading", "coding", "hiking"]
}
```

### CRUD Operations

**Create**
```javascript
// Insert one document
db.users.insertOne({
  name: "Alice",
  age: 28,
  email: "alice@example.com"
});

// Insert multiple documents
db.users.insertMany([
  { name: "Bob", age: 35 },
  { name: "Charlie", age: 42 }
]);
```

**Read**
```javascript
// Find all documents
db.users.find();

// Find with filter
db.users.find({ age: { $gte: 30 } });

// Find one document
db.users.findOne({ name: "Alice" });

// Projection (select specific fields)
db.users.find({}, { name: 1, email: 1, _id: 0 });
```

**Update**
```javascript
// Update one document
db.users.updateOne(
  { name: "Alice" },
  { $set: { age: 29 } }
);

// Update multiple documents
db.users.updateMany(
  { age: { $lt: 30 } },
  { $inc: { age: 1 } }
);
```

**Delete**
```javascript
// Delete one document
db.users.deleteOne({ name: "Bob" });

// Delete multiple documents
db.users.deleteMany({ age: { $gte: 40 } });
```

### Aggregation Pipeline

```javascript
db.orders.aggregate([
  // Stage 1: Match documents
  { $match: { status: "completed" } },
  
  // Stage 2: Group and calculate
  { $group: {
    _id: "$customer_id",
    totalSpent: { $sum: "$amount" },
    orderCount: { $sum: 1 }
  }},
  
  // Stage 3: Sort results
  { $sort: { totalSpent: -1 } },
  
  // Stage 4: Limit results
  { $limit: 10 }
]);
```

**Common Pipeline Stages**
- $match: Filter documents
- $group: Group documents and calculate
- $project: Reshape documents
- $sort: Sort documents
- $limit: Limit number of documents
- $skip: Skip documents
- $lookup: Join collections
- $unwind: Deconstruct arrays

### Indexing

```javascript
// Create single field index
db.users.createIndex({ email: 1 });

// Create compound index
db.users.createIndex({ lastName: 1, firstName: 1 });

// Create text index for full-text search
db.articles.createIndex({ content: "text" });

// Create unique index
db.users.createIndex({ email: 1 }, { unique: true });

// Create TTL index (auto-delete after time)
db.sessions.createIndex(
  { createdAt: 1 },
  { expireAfterSeconds: 3600 }
);
```

### Replication

**Replica Set Components**
- Primary: Receives all write operations
- Secondary: Replicates primary's data
- Arbiter: Participates in elections only

**Benefits**
- High availability
- Data redundancy
- Read scaling
- Automatic failover

### Sharding

**Horizontal Partitioning**
- Distributes data across multiple machines
- Each shard contains subset of data
- Enables horizontal scaling

**Shard Key Selection**
- High cardinality
- Even distribution
- Query isolation

```javascript
// Enable sharding on database
sh.enableSharding("mydb");

// Shard collection
sh.shardCollection("mydb.users", { user_id: 1 });
```

### Schema Design Patterns

**Embedding** (Denormalization)
```javascript
// Embed related data
{
  _id: 1,
  name: "John",
  addresses: [
    { type: "home", street: "123 Main St" },
    { type: "work", street: "456 Office Blvd" }
  ]
}
```

**Referencing** (Normalization)
```javascript
// Reference by ID
{
  _id: 1,
  name: "John",
  address_ids: [101, 102]
}
```

**When to Embed**
- One-to-one relationships
- One-to-few relationships
- Data accessed together
- No duplication issues

**When to Reference**
- One-to-many relationships
- Many-to-many relationships
- Large subdocuments
- Data accessed independently

---

## Key-Value Stores - Redis

### Redis Data Structures

```mermaid
graph LR
    A[Redis Data Types] --> B[Strings]
    A --> C[Lists]
    A --> D[Sets]
    A --> E[Sorted Sets]
    A --> F[Hashes]
    A --> G[Bitmaps]
    A --> H[HyperLogLog]
    A --> I[Streams]
```

### Common Operations

**Strings**
```redis
SET user:1:name "John Doe"
GET user:1:name
INCR user:1:visits
SETEX session:abc123 3600 "session_data"  # Expire in 1 hour
```

**Lists** (Ordered collections)
```redis
LPUSH queue:jobs "job1" "job2"     # Push to left
RPUSH queue:jobs "job3"             # Push to right
LPOP queue:jobs                     # Pop from left
LRANGE queue:jobs 0 -1              # Get all items
```

**Sets** (Unique values)
```redis
SADD users:online "user1" "user2"
SISMEMBER users:online "user1"
SMEMBERS users:online
SINTER set1 set2                    # Intersection
```

**Sorted Sets** (Ordered by score)
```redis
ZADD leaderboard 100 "player1" 200 "player2"
ZRANGE leaderboard 0 -1 WITHSCORES
ZRANK leaderboard "player1"
```

**Hashes** (Field-value pairs)
```redis
HSET user:1 name "John" age 30 email "john@example.com"
HGET user:1 name
HGETALL user:1
HINCRBY user:1 age 1
```

### Use Cases

**Caching**
```redis
# Cache with expiration
SETEX cache:product:123 300 '{"name":"Product","price":99.99}'
```

**Session Storage**
```redis
# Store session data
HSET session:abc123 user_id 1 last_activity 1699999999
EXPIRE session:abc123 1800
```

**Rate Limiting**
```redis
# Simple rate limiter
INCR rate:limit:user:1
EXPIRE rate:limit:user:1 60
```

**Real-time Analytics**
```redis
# Count unique visitors
PFADD visitors:2025-01 user1 user2 user3
PFCOUNT visitors:2025-01
```

### Redis Persistence

**RDB (Redis Database Backup)**
- Point-in-time snapshots
- Compact single-file
- Faster restarts
- May lose data between saves

**AOF (Append Only File)**
- Logs every write operation
- More durable
- Larger file size
- Slower restarts

### Redis Cluster

**Benefits**
- Automatic sharding
- High availability
- Horizontal scaling
- Fault tolerance

**Architecture**
- Master-slave replication
- Hash slot distribution (16384 slots)
- Automatic failover

---

## Wide Column Stores - Cassandra

### Cassandra Architecture

```mermaid
graph TB
    A[Cassandra Cluster] --> B[Node 1]
    A --> C[Node 2]
    A --> D[Node 3]
    A --> E[Node N]
    
    B --> B1[Commit Log]
    B --> B2[Memtable]
    B --> B3[SSTable]
    
    F[Client] --> G[Any Node Coordinator]
    G --> H[Partition Key]
    H --> I[Token Ring]
```

### Data Model

**Keyspace**: Top-level namespace (like database)
**Table**: Contains rows and columns
**Partition Key**: Determines data distribution
**Clustering Key**: Determines sort order within partition

**Table Structure**
```cql
CREATE TABLE users (
  user_id UUID,
  email TEXT,
  first_name TEXT,
  last_name TEXT,
  created_at TIMESTAMP,
  PRIMARY KEY (user_id)
);

-- Composite primary key
CREATE TABLE user_events (
  user_id UUID,
  event_time TIMESTAMP,
  event_type TEXT,
  event_data TEXT,
  PRIMARY KEY (user_id, event_time)
) WITH CLUSTERING ORDER BY (event_time DESC);
```

### CQL Operations

**Insert**
```cql
INSERT INTO users (user_id, email, first_name, last_name)
VALUES (uuid(), 'john@example.com', 'John', 'Doe');
```

**Select**
```cql
-- Query by partition key
SELECT * FROM users WHERE user_id = 123e4567-e89b-12d3-a456-426614174000;

-- Range query with clustering key
SELECT * FROM user_events 
WHERE user_id = 123e4567-e89b-12d3-a456-426614174000
  AND event_time > '2025-01-01';
```

**Update**
```cql
UPDATE users 
SET email = 'newemail@example.com'
WHERE user_id = 123e4567-e89b-12d3-a456-426614174000;
```

### Consistency Levels

**Write Consistency Levels**
- ANY: At least one node (including hinted handoff)
- ONE: At least one replica
- QUORUM: Majority of replicas
- ALL: All replicas

**Read Consistency Levels**
- ONE: Return from first replica
- QUORUM: Majority must agree
- ALL: All replicas must respond

### Replication Strategy

**SimpleStrategy**: Single datacenter
```cql
CREATE KEYSPACE mykeyspace
WITH replication = {
  'class': 'SimpleStrategy',
  'replication_factor': 3
};
```

**NetworkTopologyStrategy**: Multiple datacenters
```cql
CREATE KEYSPACE mykeyspace
WITH replication = {
  'class': 'NetworkTopologyStrategy',
  'dc1': 3,
  'dc2': 2
};
```

---

## Time Series Databases

### What is a Time Series Database?

A specialized database optimized for time-stamped or time-series data:
- Sensor readings
- Monitoring metrics
- Financial data
- IoT device data
- Application logs

### InfluxDB Architecture

```mermaid
graph TB
    A[InfluxDB] --> B[Database]
    B --> C[Measurement]
    C --> D[Tags - Indexed]
    C --> E[Fields - Not Indexed]
    C --> F[Timestamp]
    
    G[Data Point] --> H[Measurement: cpu]
    H --> I[Tags: host=server01, region=us-east]
    H --> J[Fields: usage_idle=90.5, usage_system=5.2]
    H --> K[Timestamp: 1699999999]
```

### InfluxDB Concepts

**Measurement**: Similar to table
**Tags**: Indexed metadata (string only)
**Fields**: Actual data values (various types)
**Timestamp**: Primary index

**Data Structure**
```
cpu,host=server01,region=us-east usage_idle=90.5,usage_system=5.2 1699999999
│   │                          │                                  │
│   │                          │                                  └─ Timestamp
│   │                          └──────────────────────────────────── Fields
│   └─────────────────────────────────────────────────────────────── Tags
└─────────────────────────────────────────────────────────────────── Measurement
```

### InfluxDB Query Language (InfluxQL)

**Basic Query**
```sql
SELECT usage_idle, usage_system 
FROM cpu 
WHERE host = 'server01' 
  AND time > now() - 1h;
```

**Aggregation**
```sql
SELECT MEAN(usage_idle) 
FROM cpu 
WHERE time > now() - 24h 
GROUP BY time(1h), host;
```

**Common Functions**
- MEAN(): Average value
- SUM(): Total sum
- COUNT(): Count values
- MIN()/MAX(): Minimum/Maximum
- FIRST()/LAST(): First/Last value
- DERIVATIVE(): Rate of change
- DIFFERENCE(): Difference between consecutive values

### Retention Policies

**Automatic Data Management**
```sql
-- Create retention policy
CREATE RETENTION POLICY "one_week" 
ON "mydb" 
DURATION 7d 
REPLICATION 1 
DEFAULT;

-- Show retention policies
SHOW RETENTION POLICIES ON mydb;
```

**Downsampling with Continuous Queries**
```sql
CREATE CONTINUOUS QUERY "cq_1h_mean" ON "mydb"
BEGIN
  SELECT MEAN(*) 
  INTO "one_year"."downsampled_cpu"
  FROM "one_week"."cpu"
  GROUP BY time(1h), *
END;
```

### Time Series Best Practices

**Schema Design**
- Use tags for metadata (low cardinality)
- Use fields for actual measurements
- Avoid high cardinality tags
- Keep tag values consistent

**High Cardinality Problem**
```
BAD:  measurement,user_id=12345 value=100
GOOD: measurement,region=us-east user_id=12345,value=100
```

### Prometheus vs InfluxDB

| Feature | InfluxDB | Prometheus |
|---------|----------|------------|
| Purpose | General time series | Monitoring focused |
| Data Model | Measurement/Tags/Fields | Metrics/Labels |
| Query Language | InfluxQL, Flux | PromQL |
| Push vs Pull | Push model | Pull model |
| Storage | Disk-based | Memory + Disk |
| Clustering | Commercial (InfluxDB Enterprise) | Federation |

### Common Time Series Patterns

**Rolling Window Aggregation**
```sql
SELECT MEAN(value) 
FROM measurement 
WHERE time > now() - 1d 
GROUP BY time(5m);
```

**Anomaly Detection**
```sql
SELECT value 
FROM measurement 
WHERE time > now() - 1h 
  AND value > (
    SELECT MEAN(value) + 3 * STDDEV(value) 
    FROM measurement 
    WHERE time > now() - 24h
  );
```

---

## NoSQL vs SQL

### Comparison Table

| Aspect | SQL (RDBMS) | NoSQL |
|--------|-------------|-------|
| Data Model | Tables with rows/columns | Various (document, key-value, etc.) |
| Schema | Fixed, predefined | Flexible, dynamic |
| Scalability | Vertical (scale up) | Horizontal (scale out) |
| Transactions | ACID compliant | BASE (eventual consistency) |
| Relationships | JOINs, foreign keys | Embedding or references |
| Query Language | SQL (standardized) | Database-specific APIs |
| Use Cases | Complex queries, transactions | Big data, real-time, high scale |
| Consistency | Strong consistency | Eventual consistency |

### When to Use NoSQL

**Choose NoSQL When**
- Handling massive amounts of data
- High velocity data (IoT, sensors)
- Unpredictable data structure
- Need horizontal scaling
- Geographic distribution required
- Schema changes frequently
- Real-time analytics needed

**Choose SQL When**
- Complex transactions required
- Strong consistency needed
- Established schema
- Complex queries with JOINs
- ACID compliance critical
- Structured data
- Regulatory compliance (financial data)

---

## Use Cases and Best Practices

### Document Database Use Cases

**Content Management**
```javascript
// Blog post with comments
{
  _id: "post123",
  title: "NoSQL Guide",
  author: "John Doe",
  content: "...",
  tags: ["database", "nosql"],
  comments: [
    { user: "Alice", text: "Great post!", date: ISODate() }
  ]
}
```

**User Profiles**
```javascript
{
  user_id: "user123",
  profile: {
    name: "John",
    preferences: { theme: "dark", language: "en" },
    settings: { notifications: true }
  }
}
```

### Key-Value Use Cases

**Session Management**
```python
# Store session with TTL
redis.setex(f"session:{session_id}", 3600, json.dumps(session_data))
```

**Feature Flags**
```python
redis.hset("features", "new_ui", "enabled")
is_enabled = redis.hget("features", "new_ui") == "enabled"
```

### Time Series Use Cases

**IoT Monitoring**
```sql
-- Write sensor data
INSERT sensor_data,device_id=sensor1,location=factory1 
  temperature=25.5,humidity=60.2,pressure=1013.25
```

**Application Performance Monitoring**
```sql
SELECT MEAN(response_time) 
FROM api_metrics 
WHERE endpoint = '/api/users' 
  AND time > now() - 1h 
GROUP BY time(5m);
```

### Best Practices

**Data Modeling**
1. Understand query patterns first
2. Design schema for your queries
3. Consider data access patterns
4. Plan for data growth
5. Test with production-like data

**Performance Optimization**
1. Use appropriate indexes
2. Implement caching strategies
3. Monitor query performance
4. Optimize data structure
5. Use connection pooling

**Security**
1. Enable authentication
2. Use role-based access control
3. Encrypt data in transit and at rest
4. Regular security audits
5. Keep databases updated

**Backup and Recovery**
1. Regular automated backups
2. Test restore procedures
3. Implement point-in-time recovery
4. Geographic redundancy
5. Document recovery procedures

---

## Quick Reference

### MongoDB Cheat Sheet
```javascript
// CRUD
db.collection.insertOne(doc)
db.collection.find(query)
db.collection.updateOne(filter, update)
db.collection.deleteOne(filter)

// Aggregation
db.collection.aggregate([stages])

// Indexes
db.collection.createIndex({field: 1})
```

### Redis Cheat Sheet
```redis
# Strings
SET key value
GET key
INCR key

# Lists
LPUSH key value
RPOP key

# Sets
SADD key member
SMEMBERS key

# Hashes
HSET key field value
HGETALL key
```

### Cassandra Cheat Sheet
```cql
-- Create
CREATE TABLE table_name (...);

-- Insert
INSERT INTO table VALUES (...);

-- Select
SELECT * FROM table WHERE partition_key = ?;

-- Update
UPDATE table SET field = value WHERE key = ?;
```

### InfluxDB Cheat Sheet
```sql
-- Write
INSERT measurement,tag1=val1 field1=val1 timestamp

-- Query
SELECT field1 FROM measurement WHERE time > now() - 1h;

-- Aggregate
SELECT MEAN(field1) FROM measurement GROUP BY time(5m);
```