# Graph, Vector, and Specialized Database Revision Notes

## Table of Contents
1. [Graph Databases - Neo4j](#graph-databases---neo4j)
2. [Vector Databases](#vector-databases)
3. [Search Databases](#search-databases)
4. [NewSQL Databases](#newsql-databases)
5. [Multi-Model Databases](#multi-model-databases)
6. [Database Selection Guide](#database-selection-guide)

---

## Graph Databases - Neo4j

### Graph Database Fundamentals

**What is a Graph Database?**
A database that uses graph structures with nodes, edges, and properties to represent and store data, optimized for traversing relationships.

```mermaid
graph LR
    A[Person: Alice] -->|KNOWS| B[Person: Bob]
    A -->|WORKS_AT| C[Company: TechCorp]
    B -->|WORKS_AT| C
    A -->|LIKES| D[Product: Laptop]
    B -->|PURCHASED| D
    
    style A fill:#e1f5fe
    style B fill:#e1f5fe
    style C fill:#f3e5f5
    style D fill:#fff9c4
```

### Neo4j Core Concepts

**Nodes (Vertices)**
- Represent entities (people, places, things)
- Can have labels (types)
- Store properties as key-value pairs

**Relationships (Edges)**
- Connect nodes
- Have direction
- Must have a type
- Can store properties

**Properties**
- Key-value pairs on nodes and relationships
- Support various data types

**Labels**
- Group nodes into categories
- Multiple labels per node
- Used for indexing and constraints

### Property Graph Model

```
(alice:Person {name: "Alice", age: 30})
    -[:KNOWS {since: 2020}]->
(bob:Person {name: "Bob", age: 32})
    -[:WORKS_AT {role: "Developer"}]->
(techcorp:Company {name: "TechCorp"})
```

### Cypher Query Language

**Creating Nodes**
```cypher
// Create single node
CREATE (n:Person {name: "Alice", age: 30})

// Create multiple nodes
CREATE 
  (alice:Person {name: "Alice"}),
  (bob:Person {name: "Bob"}),
  (company:Company {name: "TechCorp"})
```

**Creating Relationships**
```cypher
// Create relationship between existing nodes
MATCH (a:Person {name: "Alice"}), (b:Person {name: "Bob"})
CREATE (a)-[:KNOWS {since: 2020}]->(b)

// Create nodes and relationships together
CREATE (a:Person {name: "Alice"})
  -[:WORKS_AT {role: "Manager"}]->
  (c:Company {name: "TechCorp"})
```

**Reading Data (MATCH)**
```cypher
// Find all persons
MATCH (p:Person)
RETURN p

// Find relationships
MATCH (p:Person)-[r:KNOWS]->(friend:Person)
RETURN p.name, friend.name, r.since

// Pattern matching with WHERE
MATCH (p:Person)
WHERE p.age > 25
RETURN p.name, p.age

// Find paths
MATCH path = (a:Person {name: "Alice"})
             -[:KNOWS*1..3]->
             (friend:Person)
RETURN path
```

**Updating Data**
```cypher
// Update properties
MATCH (p:Person {name: "Alice"})
SET p.age = 31, p.email = "alice@example.com"

// Add labels
MATCH (p:Person {name: "Alice"})
SET p:Manager

// Remove properties
MATCH (p:Person {name: "Alice"})
REMOVE p.email
```

**Deleting Data**
```cypher
// Delete node (must delete relationships first)
MATCH (p:Person {name: "Bob"})-[r]-()
DELETE r, p

// Delete with DETACH (deletes relationships automatically)
MATCH (p:Person {name: "Bob"})
DETACH DELETE p
```

### Advanced Cypher Patterns

**Aggregation**
```cypher
// Count relationships
MATCH (p:Person)-[:KNOWS]->()
RETURN p.name, COUNT(*) as friendCount
ORDER BY friendCount DESC

// Collect values
MATCH (p:Person)-[:LIKES]->(product:Product)
RETURN p.name, COLLECT(product.name) as likedProducts
```

**Shortest Path**
```cypher
// Find shortest path between two nodes
MATCH path = shortestPath(
  (alice:Person {name: "Alice"})
  -[:KNOWS*]->
  (charlie:Person {name: "Charlie"})
)
RETURN path
```

**Recommendations**
```cypher
// Friend of friend recommendations
MATCH (user:Person {name: "Alice"})
      -[:KNOWS]->(:Person)
      -[:KNOWS]->(recommendation:Person)
WHERE NOT (user)-[:KNOWS]->(recommendation)
  AND user <> recommendation
RETURN DISTINCT recommendation.name
```

**Pattern Comprehension**
```cypher
MATCH (p:Person)
RETURN p.name,
  [(p)-[:KNOWS]->(friend) | friend.name] as friends
```

### Indexes and Constraints

**Create Index**
```cypher
// Single property index
CREATE INDEX person_name_index FOR (p:Person) ON (p.name)

// Composite index
CREATE INDEX person_name_age_index 
FOR (p:Person) ON (p.name, p.age)

// Full-text index
CREATE FULLTEXT INDEX person_fulltext 
FOR (p:Person) ON EACH [p.name, p.bio]
```

**Constraints**
```cypher
// Unique constraint
CREATE CONSTRAINT person_email_unique
FOR (p:Person) REQUIRE p.email IS UNIQUE

// Existence constraint (Enterprise)
CREATE CONSTRAINT person_name_exists
FOR (p:Person) REQUIRE p.name IS NOT NULL

// Node key (combination must be unique)
CREATE CONSTRAINT person_key
FOR (p:Person) REQUIRE (p.firstName, p.lastName) IS NODE KEY
```

### Graph Algorithms

**Centrality Algorithms**
- PageRank: Importance based on connections
- Betweenness: Bridge nodes in network
- Closeness: Average distance to all nodes
- Degree: Number of connections

**Community Detection**
- Louvain: Detect communities/clusters
- Label Propagation: Fast community detection
- Weakly Connected Components: Find disconnected groups

**Pathfinding**
- Shortest Path: Minimal distance
- All Shortest Paths: All minimal paths
- Dijkstra: Weighted shortest path
- A*: Heuristic pathfinding

**Example: PageRank**
```cypher
CALL gds.pageRank.stream('myGraph')
YIELD nodeId, score
RETURN gds.util.asNode(nodeId).name AS name, score
ORDER BY score DESC
LIMIT 10
```

### Use Cases

**Social Networks**
```cypher
// Find mutual friends
MATCH (user:Person {name: "Alice"})
      -[:KNOWS]-(friend:Person)
      -[:KNOWS]-(mutualFriend:Person)
WHERE user <> mutualFriend
  AND NOT (user)-[:KNOWS]-(mutualFriend)
RETURN mutualFriend.name, COUNT(*) as mutualConnections
ORDER BY mutualConnections DESC
```

**Fraud Detection**
```cypher
// Find suspicious patterns (e.g., multiple accounts same address)
MATCH (account1:Account)-[:HAS_ADDRESS]->(address:Address)
      <-[:HAS_ADDRESS]-(account2:Account)
WHERE account1 <> account2
  AND account1.createdDate > date('2025-01-01')
  AND account2.createdDate > date('2025-01-01')
RETURN address.street, 
       COLLECT(account1.accountNumber) as suspiciousAccounts
```

**Recommendation Engine**
```cypher
// Collaborative filtering
MATCH (user:User {id: $userId})-[:PURCHASED]->(p:Product)
      <-[:PURCHASED]-(other:User)-[:PURCHASED]->(recommendation:Product)
WHERE NOT (user)-[:PURCHASED]->(recommendation)
RETURN recommendation.name, COUNT(*) as score
ORDER BY score DESC
LIMIT 10
```

**Knowledge Graphs**
```cypher
// Entity relationships
MATCH (entity:Entity {name: "Python"})
      -[r:RELATED_TO]-(related:Entity)
RETURN entity.name, TYPE(r), related.name, r.strength
ORDER BY r.strength DESC
```

---

## Vector Databases

### What are Vector Databases?

Specialized databases designed to store and query high-dimensional vectors (embeddings) generated by machine learning models.

```mermaid
graph TB
    A[Text/Image/Audio] --> B[ML Model]
    B --> C[Vector Embeddings]
    C --> D[Vector Database]
    D --> E[Similarity Search]
    E --> F[Similar Items]
    
    G[Query: "Find similar products"] --> B
```

### Vector Database Concepts

**Vector Embeddings**
- Numerical representations of data
- Capture semantic meaning
- High-dimensional (100-1536+ dimensions)
- Generated by ML models

**Similarity Search**
- Find nearest neighbors
- Based on distance metrics
- Returns most similar items
- Sub-second query times

**Distance Metrics**
- Cosine Similarity: Angle between vectors
- Euclidean Distance: Straight-line distance
- Dot Product: Vector multiplication
- Manhattan Distance: Sum of absolute differences

### Popular Vector Databases

```mermaid
graph LR
    A[Vector Databases] --> B[Pinecone]
    A --> C[Weaviate]
    A --> D[ChromaDB]
    A --> E[Milvus]
    A --> F[Qdrant]
    A --> G[FAISS]
    
    B --> B1[Fully Managed]
    C --> C1[Hybrid Search]
    D --> D1[Lightweight]
    E --> E1[High Performance]
    F --> F1[Rust-based]
    G --> G1[In-memory]
```

### Pinecone

**Characteristics**
- Fully managed, serverless
- Cloud-native architecture
- High-performance similarity search
- Real-time indexing
- Auto-scaling

**Basic Operations**
```python
import pinecone

# Initialize
pinecone.init(api_key="YOUR_API_KEY", environment="us-west1-gcp")

# Create index
pinecone.create_index(
    name="product-embeddings",
    dimension=768,
    metric="cosine"
)

# Connect to index
index = pinecone.Index("product-embeddings")

# Upsert vectors
index.upsert(vectors=[
    ("id1", [0.1, 0.2, ...], {"product": "laptop", "category": "electronics"}),
    ("id2", [0.3, 0.4, ...], {"product": "phone", "category": "electronics"})
])

# Query
results = index.query(
    vector=[0.15, 0.25, ...],
    top_k=10,
    include_metadata=True
)

# Query with filter
results = index.query(
    vector=[0.15, 0.25, ...],
    top_k=10,
    filter={"category": "electronics"}
)
```

### Weaviate

**Characteristics**
- Open-source
- Hybrid search (vector + keyword)
- GraphQL API
- Multi-modal support
- Built-in ML models

**Schema and Operations**
```python
import weaviate

# Connect
client = weaviate.Client("http://localhost:8080")

# Create schema
schema = {
    "classes": [{
        "class": "Product",
        "vectorizer": "text2vec-openai",
        "properties": [
            {"name": "name", "dataType": ["string"]},
            {"name": "description", "dataType": ["text"]},
            {"name": "price", "dataType": ["number"]}
        ]
    }]
}
client.schema.create(schema)

# Add data
client.data_object.create({
    "name": "Laptop",
    "description": "High-performance laptop for developers",
    "price": 1299
}, "Product")

# Vector search
result = client.query.get(
    "Product", ["name", "description", "price"]
).with_near_text({
    "concepts": ["portable computer for coding"]
}).with_limit(5).do()

# Hybrid search (vector + keyword)
result = client.query.get(
    "Product", ["name", "description"]
).with_hybrid(
    query="laptop",
    alpha=0.5  # 0=keyword, 1=vector
).with_limit(10).do()
```

### ChromaDB

**Characteristics**
- Open-source, lightweight
- Embedded or client-server
- Python-first
- Easy integration
- Local or distributed

**Basic Operations**
```python
import chromadb

# Initialize client
client = chromadb.Client()

# Create collection
collection = client.create_collection(name="documents")

# Add documents
collection.add(
    documents=[
        "This is a document about Python",
        "This is a document about JavaScript",
        "This is a document about databases"
    ],
    metadatas=[
        {"topic": "programming"},
        {"topic": "programming"},
        {"topic": "database"}
    ],
    ids=["id1", "id2", "id3"]
)

# Query
results = collection.query(
    query_texts=["programming languages"],
    n_results=2
)

# Query with filter
results = collection.query(
    query_texts=["programming"],
    n_results=5,
    where={"topic": "programming"}
)
```

### FAISS (Facebook AI Similarity Search)

**Characteristics**
- In-memory library
- Extremely fast
- Not a full database
- Various index types
- Good for research

**Basic Usage**
```python
import faiss
import numpy as np

# Create sample vectors
dimension = 128
vectors = np.random.random((1000, dimension)).astype('float32')

# Create index
index = faiss.IndexFlatL2(dimension)  # L2 distance
index.add(vectors)

# Search
k = 5  # number of nearest neighbors
query_vector = np.random.random((1, dimension)).astype('float32')
distances, indices = index.search(query_vector, k)
```

### Vector Database Use Cases

**Semantic Search**
```python
# Search documents by meaning
query = "machine learning algorithms"
results = vector_db.search(
    vector=embedding_model.encode(query),
    top_k=10
)
```

**Recommendation Systems**
```python
# Find similar products
product_vector = get_product_embedding(product_id)
similar_products = vector_db.query(
    vector=product_vector,
    top_k=5,
    filter={"category": "electronics"}
)
```

**Question Answering (RAG)**
```python
# Retrieval Augmented Generation
user_question = "What is vector database?"
question_embedding = embedding_model.encode(user_question)

# Retrieve relevant context
relevant_docs = vector_db.query(
    vector=question_embedding,
    top_k=3
)

# Generate answer using LLM with context
answer = llm.generate(
    prompt=f"Context: {relevant_docs}\n\nQuestion: {user_question}"
)
```

**Image Similarity**
```python
# Find similar images
image_vector = image_model.encode(image)
similar_images = vector_db.query(
    vector=image_vector,
    top_k=10
)
```

**Anomaly Detection**
```python
# Find outliers
normal_vectors = get_normal_behavior_vectors()
new_event_vector = encode_event(new_event)

# Check distance to normal behavior
distances = vector_db.query(
    vector=new_event_vector,
    top_k=1
)

if distances[0] > threshold:
    flag_as_anomaly(new_event)
```

### Vector Indexing Algorithms

**HNSW (Hierarchical Navigable Small World)**
- Graph-based algorithm
- Fast search
- High recall
- Used by: Weaviate, Qdrant

**IVF (Inverted File Index)**
- Partition vectors into clusters
- Search within clusters
- Trade recall for speed
- Used by: Pinecone, Milvus

**LSH (Locality-Sensitive Hashing)**
- Hash similar vectors to same bucket
- Approximate search
- Fast for high dimensions

**Product Quantization**
- Compress vectors
- Reduce memory usage
- Faster search
- Slight accuracy loss

### Best Practices

**Embedding Generation**
1. Use appropriate models for your data type
2. Consistent embedding dimensions
3. Normalize vectors if needed
4. Cache embeddings to avoid recomputation

**Index Optimization**
1. Choose right index type for use case
2. Balance speed vs accuracy
3. Consider dataset size
4. Monitor query performance

**Hybrid Search**
1. Combine vector and keyword search
2. Use metadata filters
3. Implement reranking
4. Tune alpha parameter

---

## Search Databases

### Elasticsearch

**What is Elasticsearch?**
Distributed, RESTful search and analytics engine built on Apache Lucene.

**Core Concepts**
- Index: Collection of documents
- Document: JSON object
- Shard: Subset of index
- Replica: Copy of shard

**Basic Operations**
```json
// Index document
PUT /products/_doc/1
{
  "name": "Laptop",
  "category": "Electronics",
  "price": 1299,
  "description": "High-performance laptop"
}

// Search with query
GET /products/_search
{
  "query": {
    "match": {
      "description": "high performance"
    }
  }
}

// Aggregation
GET /products/_search
{
  "aggs": {
    "avg_price": {
      "avg": { "field": "price" }
    }
  }
}

// Full-text search with filters
GET /products/_search
{
  "query": {
    "bool": {
      "must": [
        { "match": { "description": "laptop" } }
      ],
      "filter": [
        { "range": { "price": { "lte": 1500 } } }
      ]
    }
  }
}
```

**Analyzers and Tokenization**
```json
// Custom analyzer
PUT /products
{
  "settings": {
    "analysis": {
      "analyzer": {
        "custom_analyzer": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": ["lowercase", "stop", "snowball"]
        }
      }
    }
  }
}
```

**Use Cases**
- Full-text search
- Log and event analytics
- Application monitoring
- Security analytics
- Business intelligence

### Apache Solr

Similar to Elasticsearch but:
- Older, more mature
- Better for complex queries
- Stronger faceting capabilities
- Document-centric

---

## NewSQL Databases

### What is NewSQL?

Modern relational databases that provide:
- ACID guarantees
- SQL interface
- Horizontal scalability
- High performance

### Examples

**CockroachDB**
- PostgreSQL compatible
- Distributed SQL
- Automatic sharding
- Strong consistency

**Google Spanner**
- Globally distributed
- Strong consistency
- SQL interface
- TrueTime for consistency

**VoltDB**
- In-memory database
- ACID transactions
- Horizontal scaling
- Real-time analytics

### When to Use NewSQL

**Choose NewSQL When**
- Need SQL with horizontal scaling
- Require ACID transactions at scale
- Want familiar SQL interface
- Need global distribution
- Strong consistency required

---

## Multi-Model Databases

### What are Multi-Model Databases?

Databases supporting multiple data models (document, graph, key-value, etc.) in a single engine.

### ArangoDB

**Supports**
- Document store
- Key-value store
- Graph database

**Example**
```javascript
// Document operations
db._collection("users").insert({
  name: "Alice",
  age: 30
});

// Graph operations
db._collection("knows").insert({
  _from: "users/alice",
  _to: "users/bob",
  since: 2020
});

// Graph query (AQL)
FOR v, e, p IN 1..3 OUTBOUND 'users/alice' knows
  RETURN p
```

### Cosmos DB

**Supports**
- Document (MongoDB API)
- Key-value
- Graph (Gremlin API)
- Column-family (Cassandra API)
- Table storage

**Benefits**
- Single database, multiple APIs
- Global distribution
- Multi-master writes
- Elastic scaling

---

## Database Selection Guide

### Decision Matrix

```mermaid
graph TD
    A[Data Requirements] --> B{Data Structure?}
    
    B -->|Structured, Complex Queries| C[SQL Database]
    B -->|Semi-structured, Flexible| D[NoSQL]
    B -->|Relationships Critical| E[Graph Database]
    B -->|High-dim Vectors| F[Vector Database]
    
    D --> G{NoSQL Type?}
    G -->|Documents| H[MongoDB, CouchDB]
    G -->|Key-Value| I[Redis, DynamoDB]
    G -->|Wide Column| J[Cassandra, HBase]
    G -->|Time Series| K[InfluxDB, TimescaleDB]
```

### Selection Criteria

**Data Model**
| If your data is... | Consider... |
|-------------------|-------------|
| Highly structured with relationships | SQL (PostgreSQL, MySQL) |
| Documents with nested data | MongoDB, CouchDB |
| Simple key-value pairs | Redis, DynamoDB |
| Time-stamped metrics | InfluxDB, Prometheus |
| Network of relationships | Neo4j, Neptune |
| High-dimensional vectors | Pinecone, Weaviate |
| Full-text search needed | Elasticsearch, Solr |

**Scalability Needs**
| Requirement | Database Choice |
|-------------|-----------------|
| Vertical scaling | SQL databases |
| Horizontal scaling | NoSQL (Cassandra, MongoDB) |
| Global distribution | Cosmos DB, Spanner |
| Extreme write throughput | Cassandra, ScyllaDB |
| Extreme read throughput | Redis, Memcached |

**Consistency Requirements**
| Need | Database |
|------|----------|
| Strong consistency | SQL, MongoDB (with options) |
| Eventual consistency | Cassandra, DynamoDB |
| Tunable consistency | Cassandra, Cosmos DB |

**Query Patterns**
| Pattern | Best Choice |
|---------|-------------|
| Complex JOINs | SQL databases |
| Aggregations | MongoDB, Elasticsearch |
| Graph traversals | Neo4j |
| Similarity search | Vector databases |
| Full-text search | Elasticsearch, Solr |
| Real-time analytics | InfluxDB, Druid |

### Polyglot Persistence

**Use Multiple Databases**
```
Application Architecture:
├── PostgreSQL (transactional data)
├── MongoDB (user profiles, content)
├── Redis (caching, sessions)
├── Elasticsearch (search)
├── Neo4j (recommendations)
└── InfluxDB (metrics)
```

**Benefits**
- Use right tool for each job
- Optimize for specific use cases
- Better performance
- More maintainability

**Challenges**
- Increased complexity
- Data consistency across systems
- More operational overhead
- Learning curve

---

## Quick Reference

### Graph Database (Neo4j) Cheat Sheet
```cypher
// Create
CREATE (n:Label {property: value})

// Match
MATCH (n:Label) WHERE n.property = value RETURN n

// Relationship
CREATE (a)-[:TYPE {prop: value}]->(b)

// Path
MATCH path = (a)-[:TYPE*1..3]->(b) RETURN path
```

### Vector Database Comparison

| Feature | Pinecone | Weaviate | ChromaDB |
|---------|----------|----------|----------|
| Deployment | Managed | Open-source | Open-source |
| Best For | Production | Hybrid search | Prototyping |
| Pricing | Usage-based | Self-hosted | Free |
| Latency | Low | Low-Medium | Medium |

### Elasticsearch Cheat Sheet
```json
// Index
PUT /index/_doc/id { ... }

// Search
GET /index/_search { "query": { ... } }

// Aggregate
GET /index/_search { "aggs": { ... } }

// Update
POST /index/_update/id { "doc": { ... } }
```

### Database Selection Checklist

1. **Analyze Data Characteristics**
   - Structure (structured, semi-structured, unstructured)
   - Volume (MB, GB, TB, PB)
   - Velocity (batch, real-time, streaming)
   - Relationships (simple, complex, graph)

2. **Define Access Patterns**
   - Read vs write ratio
   - Query complexity
   - Latency requirements
   - Consistency needs

3. **Consider Operations**
   - Scaling strategy
   - Backup and recovery
   - Monitoring and maintenance
   - Team expertise

4. **Evaluate Trade-offs**
   - Performance vs consistency
   - Flexibility vs structure
   - Cost vs features
   - Simplicity vs functionality