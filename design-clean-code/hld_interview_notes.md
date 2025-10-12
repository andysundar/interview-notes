# High-Level Design (HLD) - Interview Revision Notes

## 📑 Table of Contents

- [What is High-Level Design?](#what-is-high-level-design)
- [Most Commonly Asked Interview Questions](#most-commonly-asked-interview-questions)
  - [FAANG Favorites](#-faang-favorites-asked-80-of-the-time)
  - [Questions by Category](#-questions-by-category)
- [Interview Flow & Framework](#interview-flow--framework)
  - [7-Step Approach](#7-step-approach-45-60-minutes)
  - [Sample Problem Approach](#sample-problem-approach-url-shortener)
- [Experience Level Expectations](#experience-level-expectations)
- [Core Components](#core-components)
  - [Client Layer](#client-layer)
  - [Load Balancer](#load-balancer)
  - [Application Servers](#application-servers)
  - [Databases](#databases)
  - [Cache](#cache)
  - [Message Queue](#message-queue)
  - [CDN](#cdn)
- [Key Design Principles](#key-design-principles)
- [Common Architecture Patterns](#common-architecture-patterns)
- [System Design Diagram](#system-design-diagram)
- [Scalability Strategies](#scalability-strategies)
- [Design Decision Formulas & Calculations](#design-decision-formulas--calculations)
  - [Traffic & Load Estimation](#traffic--load-estimation)
  - [Storage Calculations](#storage-calculations)
  - [Bandwidth Calculations](#bandwidth-calculations)
  - [Cache Size Calculation](#cache-size-calculation)
  - [Database Sharding](#database-sharding)
  - [Availability & SLA](#availability--sla)
  - [Decision Making Cheatsheet](#decision-making-cheatsheet)
- [Important Considerations](#important-considerations)
- [Interview Tips & Best Practices](#interview-tips--best-practices)
  - [DO](#-do)
  - [DON'T](#-dont)
  - [Quick Interview Cheat Sheet](#quick-interview-cheat-sheet)

---

## What is High-Level Design?

High-Level Design (HLD) is an architectural blueprint that describes the overall system structure, major components, and their interactions without diving into implementation details.

**Purpose:**
- Provides a bird's-eye view of the system
- Identifies major components and their relationships
- Defines data flow and communication patterns
- Establishes scalability and reliability strategies

---

## Core Components

### Client Layer
- **Web Clients**: Browsers, mobile apps
- **API Clients**: Third-party integrations
- **Role**: Initiates requests to the system

### Load Balancer
- **Purpose**: Distributes incoming traffic across multiple servers
- **Types**: Layer 4 (TCP), Layer 7 (HTTP)
- **Algorithms**: Round Robin, Least Connections, IP Hash
- **Examples**: NGINX, HAProxy, AWS ELB

### Application Servers
- **Function**: Business logic processing
- **Characteristics**: Stateless for horizontal scaling
- **Deployment**: Containers (Docker), VMs, Serverless

### Databases
- **SQL**: PostgreSQL, MySQL (ACID compliance, structured data)
- **NoSQL**: MongoDB (documents), Cassandra (wide-column), Redis (key-value)
- **Patterns**: Master-Slave, Master-Master, Sharding

### Cache
- **Purpose**: Reduce database load, improve response time
- **Types**: Application cache, CDN cache, Database cache
- **Technologies**: Redis, Memcached
- **Strategies**: Cache-aside, Write-through, Write-behind

### Message Queue
- **Purpose**: Asynchronous processing, decoupling services
- **Use Cases**: Email notifications, background jobs, event streaming
- **Technologies**: RabbitMQ, Kafka, AWS SQS

### CDN
- **Purpose**: Serve static content from edge locations
- **Benefits**: Reduced latency, bandwidth optimization
- **Examples**: CloudFlare, AWS CloudFront, Akamai

---

## Key Design Principles

1. **Scalability**: Ability to handle increased load
   - Horizontal: Add more machines
   - Vertical: Increase machine capacity

2. **Availability**: System uptime and fault tolerance
   - Redundancy and replication
   - Failover mechanisms

3. **Reliability**: Consistent performance under normal conditions
   - Data consistency
   - Error handling

4. **Maintainability**: Ease of updates and debugging
   - Modular design
   - Clear documentation

5. **Security**: Protection against threats
   - Authentication & Authorization
   - Encryption (in-transit and at-rest)

---

## Common Architecture Patterns

**Monolithic**: Single deployable unit (simple but hard to scale)

**Microservices**: Independent services communicating via APIs
- Pros: Scalability, technology diversity
- Cons: Complexity, distributed system challenges

**Event-Driven**: Components communicate through events
- Good for: Real-time systems, loose coupling

**Serverless**: Execute code without managing servers
- Good for: Event-driven workloads, cost optimization

---

## System Design Diagram

```
                         [Users/Clients]
                               |
                               ↓
                         [DNS/CDN Layer]
                               |
                               ↓
                      [Load Balancer (L7)]
                               |
                    ___________↓___________
                   |                       |
                   ↓                       ↓
          [Web Server 1]           [Web Server 2]
                   |                       |
                   |_____       ___________|
                         |     |
                         ↓     ↓
                    [Application Layer]
                    /       |        \
                   ↓        ↓         ↓
              [Cache]  [Database]  [Message Queue]
             (Redis)   /        \    (RabbitMQ)
                      ↓          ↓
                  [Primary]  [Replica]
                  (Master)   (Slave)
                      
                               ↓
                      [Object Storage]
                         (S3/Blob)
```

**Data Flow:**
1. Client request → DNS/CDN (static content served)
2. Dynamic requests → Load Balancer
3. Load Balancer → Application Servers
4. Application checks Cache → If miss, query Database
5. Async tasks → Message Queue → Workers
6. Files → Object Storage

---

## Scalability Strategies

**Database Scaling:**
- **Replication**: Master-slave for read scaling
- **Sharding**: Horizontal partitioning (user ID, geography)
- **Indexing**: Optimize query performance

**Application Scaling:**
- **Stateless servers**: Session data in Redis/DB
- **Auto-scaling**: Based on CPU/memory metrics
- **Containerization**: Docker + Kubernetes

**Caching Strategy:**
- **Cache frequently accessed data**
- **TTL (Time To Live)** for cache invalidation
- **Cache warming** for predictable loads

---

## Important Considerations

### CAP Theorem
- **Consistency**: All nodes see same data
- **Availability**: System responds to requests
- **Partition Tolerance**: Works despite network failures
- *Can only achieve 2 out of 3*

### Data Consistency Models
- **Strong Consistency**: Immediate consistency (SQL)
- **Eventual Consistency**: Temporary inconsistency acceptable (NoSQL)

### Latency vs Throughput
- **Latency**: Time to process single request
- **Throughput**: Requests processed per unit time

### Single Point of Failure (SPOF)
- Identify and eliminate SPOFs
- Use redundancy and failover

---

## Most Commonly Asked Interview Questions

### 🔥 FAANG Favorites (Asked 80% of the Time)

**Beginner Level (0-3 years):**
- Design URL Shortener (TinyURL, Bit.ly)
- Design Rate Limiter
- Design Pastebin
- Design a Basic API
- Design Real-time Chat (basic)

**Mid-Level (3-5 years):**
- Design Twitter/X Feed
- Design Instagram
- Design Uber/Lyft
- Design YouTube/Netflix (simplified)
- Design Dropbox/Google Drive
- Design WhatsApp/Messenger
- Design Notification Service
- Design Web Crawler

**Senior Level (5+ years):**
- Design Netflix (complete system)
- Design Uber (complete with maps, pricing)
- Design Facebook News Feed
- Design Google Maps
- Design Ticketing System (BookMyShow)
- Design E-commerce Platform (Amazon)
- Design Search Engine (Google)
- Design Distributed Cache
- Design Real-time Analytics System

### 📁 Questions by Category

**Social Media & Content:**
- Design Twitter (news feed, following, tweets)
- Design Instagram (photo sharing, feed, stories)
- Design TikTok (video streaming, recommendations)
- Design Reddit (upvote/downvote, threads)
- Design YouTube (video upload, streaming, comments)

**Messaging & Communication:**
- Design WhatsApp (1-1 chat, group chat, media)
- Design Slack (channels, DMs, threads)
- Design Zoom (video conferencing)
- Design Gmail (email service)

**Storage & Sharing:**
- Design Dropbox (file storage, sync)
- Design Google Drive (docs, sharing, collaboration)
- Design S3 (object storage)

**Transportation & Location:**
- Design Uber (ride matching, tracking, pricing)
- Design Google Maps (routing, traffic, ETA)
- Design Yelp (restaurant discovery, reviews)

**E-commerce & Booking:**
- Design Amazon (product catalog, cart, checkout)
- Design Ticketing System (events, seats, payments)
- Design Food Delivery (Zomato, DoorDash)

**Infrastructure & Tools:**
- Design Rate Limiter (API throttling)
- Design Load Balancer
- Design Distributed Cache (Redis, Memcached)
- Design Message Queue (Kafka, RabbitMQ)
- Design CDN (Content Delivery Network)
- Design Monitoring System (metrics, alerts)

---

## Interview Flow & Framework

### 7-Step Approach (45-60 minutes)

**Step 1: Requirements Clarification (5-8 min)**
```
Functional Requirements:
- Core features only (3-4 max)
- User actions and flows
- What's IN scope vs OUT of scope

Non-Functional Requirements:
- Scale (DAU, QPS, storage)
- Performance (latency expectations)
- Availability (99.9% vs 99.99%)
- Consistency requirements

Example Questions to Ask:
"How many daily active users?"
"What's the expected read:write ratio?"
"Do we need real-time updates?"
"Any geographic distribution?"
```

**Step 2: Back-of-Envelope Estimation (3-5 min)**
```
Calculate:
- Traffic estimates (RPS, QPS)
- Storage needs (per day, per year)
- Bandwidth requirements
- Cache size

Show your math on whiteboard!
```

**Step 3: System Interface Definition (3-5 min)**
```
Define APIs:
POST /api/v1/url/shorten
GET /api/v1/url/{shortCode}
DELETE /api/v1/url/{shortCode}

Or events/messages for event-driven systems
```

**Step 4: Data Model Design (5-7 min)**
```
- Define entities and relationships
- Choose database type (SQL/NoSQL)
- Design schema/collections
- Identify primary keys and indexes
```

**Step 5: High-Level Design (10-15 min)**
```
Draw architecture diagram:
- Client layer
- Load balancer
- Application servers
- Databases
- Caches
- Message queues
- CDN

Explain data flow for main use cases
```

**Step 6: Detailed Component Design (10-15 min)**
```
Deep dive into 2-3 critical components:
- How URL shortening works (base62 encoding?)
- Feed generation algorithm
- Sharding strategy
- Caching strategy

Discuss trade-offs for each decision
```

**Step 7: Bottlenecks & Scaling (5-10 min)**
```
Identify:
- Single points of failure
- Performance bottlenecks
- How to scale each component

Discuss:
- Monitoring and alerts
- Failure scenarios and recovery
- Future improvements
```

---

## Experience Level Expectations

### Junior Engineers (0-3 years)
- **Focus**: Basic understanding of components
- **Expected**: 
  - Identify main components (LB, servers, DB)
  - Basic caching concepts
  - Simple scaling (vertical vs horizontal)
- **NOT Expected**: 
  - Deep distributed systems knowledge
  - Production-ready designs
  - Complex consistency models

### Mid-Level Engineers (3-5 years)
- **Focus**: Scalable architecture decisions
- **Expected**:
  - Choose right databases and justify
  - Implement caching strategies
  - Handle basic sharding
  - Discuss trade-offs clearly
  - Consider failure scenarios
- **NOT Expected**:
  - Every edge case covered
  - Deep consensus algorithms

### Senior Engineers (5+ years)
- **Focus**: Production-grade systems
- **Expected**:
  - Handle ambiguous requirements
  - Design for massive scale (millions of users)
  - Complex distributed systems
  - Cross-region replication
  - Cost optimization
  - Security and compliance
  - Operational excellence
  - Lead the conversation

---

## Sample Problem Approach: URL Shortener

**1. Requirements (3 min)**
```
Functional:
✓ Generate short URL from long URL
✓ Redirect short → long URL
✓ Optional: Custom aliases
✓ Optional: Expiration

Non-Functional:
✓ 1M URLs created/day
✓ Read:Write = 100:1
✓ Low latency (<100ms)
✓ High availability (99.9%)
```

**2. Estimations (2 min)**
```
RPS = 1M / 86,400 = ~12 writes/sec
Read RPS = 12 × 100 = 1,200 reads/sec

Storage (5 years):
1M × 365 × 5 = 1.8B URLs
1.8B × 500 bytes = 900 GB

Cache (20% hot URLs):
1.8B × 0.2 × 500 bytes = 180 GB
```

**3. API Design (2 min)**
```
POST /shorten
Body: {longUrl, customAlias?, expiresAt?}
Response: {shortUrl}

GET /{shortCode}
Response: 302 Redirect
```

**4. Data Model (3 min)**
```
NoSQL (DynamoDB/Cassandra):
{
  shortCode: "abc123" (PK)
  longUrl: "https://..."
  createdAt: timestamp
  expiresAt: timestamp
  userId: "user123"
  clicks: counter
}

Index on userId for user's URLs
```

**5. High-Level Design (8 min)**
```
Client → DNS → Load Balancer → 
  → App Servers (stateless) →
    → Redis Cache (hot URLs) →
      → NoSQL DB (all URLs) →
        → Analytics Queue
```

**6. Deep Dive (12 min)**
```
Short Code Generation:
- Base62 encode (auto-increment ID)
- OR Hash (MD5) + collision handling
- 6-7 characters = 62^7 = 3.5 trillion URLs

Caching Strategy:
- Cache-aside pattern
- TTL based on access pattern
- 90% cache hit ratio target

Sharding:
- Hash-based on shortCode
- Consistent hashing for adding nodes
```

**7. Bottlenecks (5 min)**
```
Problems:
- Single DB can't handle 1.8B records
- ID generation bottleneck
- Hot URLs overload cache

Solutions:
- Shard DB by hash(shortCode)
- Use Snowflake ID generation
- Add rate limiting
- CDN for popular redirects
- Multi-region for global users
```

---

## Interview Tips & Best Practices

### ✅ DO:

1. **Ask Clarifying Questions Early**
   - "Should we support analytics?"
   - "What's the expected scale?"
   - "Any compliance requirements?"

2. **Think Out Loud**
   - Share your thought process
   - "I'm considering X vs Y because..."

3. **Draw Diagrams**
   - Visual representation is key
   - Use boxes, arrows, labels
   - Show data flow clearly

4. **Discuss Trade-offs**
   - Every choice has pros/cons
   - "SQL gives us ACID, but NoSQL scales better for our read-heavy pattern"

5. **Start Simple, Then Iterate**
   - Begin with basic design
   - Add complexity when asked
   - "Let's start with a single server, then we can discuss scaling"

6. **Know When to Stop**
   - Don't over-engineer
   - Focus on interviewer's signals
   - "We could add feature X, but let's verify if it's in scope"

7. **Use Real Examples**
   - "Similar to how Twitter handles..."
   - Shows practical knowledge

8. **Be Honest About Unknowns**
   - "I'm not familiar with X, but I'd approach it by..."
   - Better than making things up

### ❌ DON'T:

1. **Don't Jump to Solutions**
   - Always clarify first
   - Understand the problem fully

2. **Don't Design Everything**
   - Focus on core requirements
   - "Auth is important but out of scope for now"

3. **Don't Overcomplicate**
   - KISS principle
   - Add complexity only when justified

4. **Don't Ignore Constraints**
   - Pay attention to scale numbers
   - Design accordingly

5. **Don't Be Rigid**
   - Be open to interviewer's suggestions
   - Adapt your design based on feedback

6. **Don't Forget Trade-offs**
   - Never present "perfect" solution
   - Everything has downsides

7. **Don't Stay Silent**
   - Even if stuck, verbalize thoughts
   - "Let me think about the caching strategy..."

8. **Don't Memorize Designs**
   - Understand patterns, don't regurgitate
   - Every problem is unique

---

## Quick Interview Cheat Sheet

**Time Management:**
- 0-5 min: Requirements clarification
- 5-8 min: Capacity estimation  
- 8-10 min: API/Interface design
- 10-15 min: High-level design diagram
- 15-35 min: Deep dive into components
- 35-40 min: Bottlenecks and scaling
- 40-45 min: Q&A and refinements

**Evaluation Criteria:**
- Problem scoping ability (30%)
- System architecture knowledge (30%)
- Trade-off analysis (20%)
- Communication clarity (20%)

**Common Mistakes to Avoid:**
- Skipping requirement clarification
- No back-of-envelope calculations
- Monolithic thinking (not scalable)
- Ignoring failure scenarios
- Poor communication
- Not discussing monitoring/observability

---

## Design Decision Formulas & Calculations

### Traffic & Load Estimation

**1. Requests Per Second (RPS):**
```
RPS = (DAU × Actions per User) / 86,400 seconds
Peak RPS = RPS × 2-3 (safety margin)

Example: 10M DAU, 20 actions/day
= (10,000,000 × 20) / 86,400 = ~2,315 RPS
Peak = ~5,000-7,000 RPS
```

**2. Queries Per Second (QPS):**
```
Read QPS = Total RPS × Read Ratio
Write QPS = Total RPS × Write Ratio

Example: 2,315 RPS with 80:20 read/write
Read QPS = 2,315 × 0.8 = 1,852
Write QPS = 2,315 × 0.2 = 463
```

### Storage Calculations

**3. Database Storage:**
```
Total Storage = Records × Record Size × Replication Factor

Example: 100M users, 1KB/user, 3x replication
= 100,000,000 × 1KB × 3 = 300 GB
```

**4. Growth-Based Storage:**
```
Storage (Year N) = Initial + (Daily Records × Record Size × Days × Growth Factor)

Example: 1 TB initial, 1M records/day at 2KB, 1.2x growth
Year 1 = 1TB + (1M × 2KB × 365 × 1.2) = ~1.88 TB
```

**5. Media Storage:**
```
Total = (Files per Day × Avg File Size × Retention Days)

Example: 1M photos/day, 2MB each, 5 years retention
= 1,000,000 × 2MB × 1,825 = 3.65 PB
```

### Bandwidth Calculations

**6. Network Bandwidth:**
```
Bandwidth (Mbps) = (Avg Request Size × RPS × 8) / 1,000,000

Incoming = Write Request Size × Write RPS × 8 / 1M
Outgoing = Read Response Size × Read RPS × 8 / 1M

Example: 5KB requests at 2,000 RPS
= (5,000 × 2,000 × 8) / 1,000,000 = 80 Mbps
```

### Cache Size Calculation

**7. Cache Memory Required:**
```
Cache Size = (Hot Data %) × Total Data Size

Using 80-20 rule (80% requests for 20% data):
Cache Size = 0.2 × Total Storage

Example: 1TB total data
Cache = 0.2 × 1TB = 200 GB
```

**8. Cache Hit Ratio Impact:**
```
Effective DB Load = Total QPS × (1 - Cache Hit Ratio)

Example: 10,000 QPS, 90% cache hit
DB Load = 10,000 × (1 - 0.9) = 1,000 QPS
```

### Database Sharding

**9. Number of Shards Needed:**
```
Shards = Total Storage / Max Storage per Shard
OR
Shards = Peak QPS / Max QPS per Shard

Example: 10TB total, 1TB/shard max
= 10TB / 1TB = 10 shards
```

**10. Records per Shard:**
```
Records per Shard = Total Records / Number of Shards

Example: 1B users, 10 shards
= 1,000,000,000 / 10 = 100M per shard
```

### Connection Pool Sizing

**11. Connection Pool Size:**
```
Pool Size = ((Core Count × 2) + Effective Spindle Count)

For high-throughput:
Pool Size = (Peak Concurrent Requests / Number of App Servers) × 1.2

Example: 1000 concurrent, 10 servers
= (1000 / 10) × 1.2 = 120 connections per server
```

### Availability & SLA

**12. System Availability:**
```
Availability % = (Uptime / Total Time) × 100

99.9% (3 nines) = 8.76 hours downtime/year
99.99% (4 nines) = 52.56 minutes downtime/year
99.999% (5 nines) = 5.26 minutes downtime/year
```

**13. Composite Availability:**
```
Series (A → B → C): A_total = A₁ × A₂ × A₃
Parallel (Redundancy): A_total = 1 - (1-A₁)(1-A₂)

Example: Two 99.9% systems in parallel
= 1 - (1-0.999)(1-0.999) = 1 - 0.000001 = 99.9999%
```

### Load Balancer Distribution

**14. Server Capacity Planning:**
```
Servers Needed = (Peak RPS / RPS per Server) × Safety Factor

Example: 10,000 peak RPS, 500 RPS/server, 1.5x safety
= (10,000 / 500) × 1.5 = 30 servers
```

### Response Time & Latency

**15. Total Latency:**
```
Total Latency = Network Latency + Processing Time + DB Query Time

With Cache:
Average Latency = (Cache Hit × Cache Latency) + (Cache Miss × DB Latency)

Example: 90% cache hit, 1ms cache, 50ms DB
= (0.9 × 1) + (0.1 × 50) = 0.9 + 5 = 5.9ms
```

### CDN & Geographic Distribution

**16. CDN Storage:**
```
CDN Storage = Static Assets Size × Number of Edge Locations

Example: 500GB assets, 50 edge locations
= 500GB × 50 = 25TB total
```

### Memory Requirements

**17. Application Memory:**
```
Total RAM = (Avg Session Size × Concurrent Users) + Overhead

Example: 50KB/session, 100K concurrent, 20% overhead
= (50KB × 100,000) × 1.2 = 6 GB
```

### Queue Size Estimation

**18. Message Queue Depth:**
```
Queue Size = (Producer Rate - Consumer Rate) × Time Window

Example: 1000 msg/s produced, 800 msg/s consumed, 60s window
= (1000 - 800) × 60 = 12,000 messages in queue
```

### Data Retention & Cleanup

**19. Archival Strategy:**
```
Archive After = (Storage Limit / Daily Growth Rate)

Example: 10TB limit, 50GB/day growth
= 10,000GB / 50GB = 200 days
```

### API Rate Limiting

**20. Rate Limit Calculation:**
```
Requests per Window = (Allowed RPS × Window Duration)

Token Bucket: Refill Rate = Max Requests / Time Window

Example: 100 req/min limit
= 100 / 60 = ~1.67 requests per second refill
```

---

## Decision Making Cheatsheet

| **If you need to decide...** | **Calculate...** | **Decision Threshold** |
|------------------------------|------------------|------------------------|
| SQL vs NoSQL | Write:Read ratio, Join complexity | NoSQL if >50% writes or minimal joins |
| Caching strategy | Cache hit ratio, data freshness | Cache if >70% hit rate expected |
| Sharding | Data size, QPS per server | Shard if >1TB or >10K QPS |
| Replication | Read:Write ratio | Replicate if >80% reads |
| CDN usage | Geographic distribution, static % | CDN if >30% static content |
| Queue vs Direct call | Processing time, failure rate | Queue if process >5s or async acceptable |
| Horizontal vs Vertical | Cost, scalability needs | Horizontal if need >2x growth |

---

**Remember**: There's no single "correct" design. Focus on justifying your decisions based on requirements and calculated estimates!