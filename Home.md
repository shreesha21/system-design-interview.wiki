This covers the checklist of items to dive deep on while answering various system design interview problems.

# Concepts

## Framework
#### Understand the problem and establish design scope
1. What specific features are we going to build?
2. How many users does the product have?
3. How fast does the company anticipate to scale up?
4. What is the company's technology stack? What existing services we could leverage to simplify the design?

#### Propose high level design and get a buy-in
1. Come up with an initial blueprint for the design. Ask for feedback
2. Draw box diagrams with key components in it
3. Back of the envelope estimation to see if it fits the scale constraints
4. Go over some concrete use-cases to clarify and discover any edge cases.

#### Design deep-dive

This is the phase where we dive deep on to system characteristics. 
- Design the most critical components FIRST.
- Dive deep on strategies for Improving performance, Bottlenecks, Resource estimations, Reducing Latency etc.
- Try not to get into unnecessary details that doesn't demonstrate our abilities and just wastes time Eg: Describing any specific algorithm step by step.

#### Wrap Up

- Error cases
- Operation Issues
- Observability/Monitoring/Automation/Metrics

#### Dos
- Always ask for clarification. Do not assume your assumption is correct
- Understand the requirements correctly
- There is no right answer. Let interviewer know on your thought process
- Suggest MULTIPLE APPROACHES if possible
- Bounce ideas off the interviewer. 
- NEVER GIVE UP

#### Don'ts
- Don't be unprepared for typical interview questions
- Don't jump into solution without clarifying requirements and assumptions
- Don't go too much into detail on a single component in the beginning
- Got stuck, ask for hints
- Communicate, DON'T THINK IN SILENCE.

## Scaling from Zero to 1M users
1. Client - WebServer
2. Separate Web Tier from Data Tier - Add Database Server
3. Add Load Balancer to redirect requests
4. Database Replication (Slave reads, Master Writes)
- Better Performance
- Reliability
- High Availability
- If Master goes down, one of the slaves can assume Master role

5. Cache Tier
##### Advantages
- Reduce Database requests
- Improve system performance
- Suitable for read intensive systems

##### Challenges
- Cache inconsistency
- Single Point of Failure(SPOF) (Multiple cache servers across DC are recommended)
- Expiration policy
- Eviction Policy

6. CDN
Caches the static content and gets returned for all the requests until TTL for that content hasn't reached. When it does, the requests goes to the webserver/S3 storage and gets cached again.

7. Stateless Web Tier - Scale Web Tier horizontally
Make the web tier stateless by storing the state information in some form of persistent storage such as RDBMS or NoSQL databases. Each web server fetches the state information from the database. This is called Stateless Web Tier.
This is simpler, more robust and scalable.

8. Multi DC replication

9. Message Queues
- A durable component stored in memory, that supports asynchronous communication. Web servers(Producer) can distribute the requests to Workers (Consumers) through these in-memory buffers called Message queues. This way, based on the load, the workers can web servers can be scaled independently.

10. Database Scaling
a) Vertical Scaling (Not feasible, higher cost, SPOF)
b) Horizontal Scaling (Sharding - separates large databases into smaller, easily managed parts(shards))

11. Logging, Metrics, Monitoring, Automation


## Estimation

## Consistent Hashing

# Case Studies

## S3 Object Storage
#### Understanding Requirements
> What features should be included in the design?

- Bucket Creation
- Object Uploading and Downloading
- Object Versioning
- Listing objects in a bucket. Similar to `aws s3 ls`

> What is the typical Data Size?

We need to store both massive objects(a few GBs or more) and a large number of small objects(tens of KBs) efficiently

> How much data to be stored in one year?

100PB

> How much of data durability and service availability should we expect?

Data Durability - 99.9999%, Service Availability - 99.99%

> Storage efficiency. 

Reduce storage costs while maintaining a high degree of reliability.

#### High Level Design
#### Design Deep Dive
#### Wrap Up

## Rate limiter

#### Understanding Requirements
#### High Level Design
#### Design Deep Dive
#### Wrap Up

## Key Value Store

### Understanding Requirements
- The size of the key-value pair is less than 10KB
- Ability to store big data
- High availability: System responds quickly, even during failures
- High scalability: They system can be scaled to support large data set
- Automatic scaling: The addition/deletion of servers should be automatic based on traffic
- Tunable consistency
- Low latency

#### CAP theorem
It is impossible for a distributed system to support more than two of these three guarantees: 
- Consistency: all clients see the same data at the same time, no matter which node they connect to.
- Availability: client which requests data gets a response even if some of the nodes are down
- Partition Tolerance: system continues to operator despite network partitions (communication break between two nodes)

Since network failure is unavoidable, a distributed system myst tolerate network partition. a CA system cannot exist in real-world applications.

#### High Level Design

System components:
- Data Partition
- Data Replication
- Consistency models
- Inconsistency resolution
- Handling failures
- System Architecture diagram
- Write Path
- Read Path

#### Data Partition
Challenges:
- Distribute data across multiple servers evenly
- Minimize data movement when nodes are added/removed

Solution: Consistent Hashing

Advantages:
- Automatic scaling: servers could be added and removed automatically depending on the load
- Heterogeneity: # of virtual nodes for a server is proportional to the server capacity. Higher capacity servers are assigned with more virtual nodes.

#### Data Replication

To achieve HA and reliability, data must be replicated asynchronously over N(configurable) servers. When the key is mapped on to the ring and if N = 3, the next 3 unique servers in the clockwise direction would replicate the data copies.
Nodes in the same data center often fail at the same time due to power outages, network issues, natural disasters. For better reliability, replicas are placed in distinct data centers and these DCs are connected through high-speed networks.

#### Handling Failures

##### Failure detection: 
Usually it requires two independent sources of information to mark a server down. Decentralized failure detection methods like Gossip protocol works best.
- Each node maintains a node-membership list, which contains member IDs and heartbeat counters
- Each node periodically increments its heartbeat counters
- Each node periodically sends heartbeats to random nodes, which in turn propogate to another set of nodes
- Once nodes receive heartbeats, membership list is updated to the latest info.
- If the heartbeat has not increased for more than predefined periods, the member is considered offline.


#### Wrap Up

## UID Generator

#### Understanding Requirements
#### High Level Design
#### Design Deep Dive
#### Wrap Up

## URL Shortener

#### Understanding Requirements
#### High Level Design
#### Design Deep Dive
#### Wrap Up

## Web Crawler

#### Understanding Requirements
#### High Level Design
#### Design Deep Dive
#### Wrap Up

## Notification System

#### Understanding Requirements
#### High Level Design
#### Design Deep Dive
#### Wrap Up

## News Feed System

#### Understanding Requirements
#### High Level Design
#### Design Deep Dive
#### Wrap Up

## Chat System

#### Understanding Requirements
#### High Level Design
#### Design Deep Dive
#### Wrap Up

## Search Auto complete system

#### Understanding Requirements
#### High Level Design
#### Design Deep Dive
#### Wrap Up

## Youtube

#### Understanding Requirements
#### High Level Design
#### Design Deep Dive
#### Wrap Up

## Google Drive

#### Understanding Requirements
#### High Level Design
#### Design Deep Dive
#### Wrap Up

## Proximity Service

#### Understanding Requirements
#### High Level Design
#### Design Deep Dive
#### Wrap Up

## Nearby Friends

#### Understanding Requirements
#### High Level Design
#### Design Deep Dive
#### Wrap Up

## Distributed Message Queue

#### Understanding Requirements
#### High Level Design
#### Design Deep Dive
#### Wrap Up

## Monitoring - Metrics/Alert System

#### Understanding Requirements
#### High Level Design
#### Design Deep Dive
#### Wrap Up

## Ad Click Event Aggregation

#### Understanding Requirements
#### High Level Design
#### Design Deep Dive
#### Wrap Up

## Hotel Reservation System

#### Understanding Requirements
#### High Level Design
#### Design Deep Dive
#### Wrap Up

## Distributed Email Service

#### Understanding Requirements
#### High Level Design
#### Design Deep Dive
#### Wrap Up

## Real-time Gaming Leaderboard

#### Understanding Requirements
#### High Level Design
#### Design Deep Dive
#### Wrap Up

## Stock Exchange

#### Understanding Requirements
#### High Level Design
#### Design Deep Dive
#### Wrap Up
