This covers the checklist of items to dive deep on while answering various system design interview problems.

# Concepts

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

## Framework
##### Understand the problem and establish design scope
1. What specific features are we going to build?
2. How many users does the product have?
3. How fast does the company anticipate to scale up?
4. What is the company's technology stack? What existing services we could leverage to simplify the design?

##### Propose high level design and get a buy-in
1. Come up with an initial blueprint for the design. Ask for feedback
2. Draw box diagrams with key components in it
3. Back of the envelope estimation to see if it fits the scale constraints
4. Go over some concrete use-cases to clarify and discover any edge cases.

##### Design deep-dive

This is the phase where we dive deep on to system characteristics. 
- Design the most critical components FIRST.
- Dive deep on strategies for Improving performance, Bottlenecks, Resource estimations, Reducing Latency etc.
- Try not to get into unnecessary details that doesn't demonstrate our abilities and just wastes time Eg: Describing any specific algorithm step by step.

##### Wrap Up

- Error cases
- Operation Issues
- Observability/Monitoring/Automation/Metrics

##### Dos
- Always ask for clarification. Do not assume your assumption is correct
- Understand the requirements correctly
- There is no right answer. Let interviewer know on your thought process
- Suggest MULTIPLE APPROACHES if possible
- Bounce ideas off the interviewer. 
- NEVER GIVE UP
##### Don'ts
- Don't be unprepared for typical interview questions
- Don't jump into solution without clarifying requirements and assumptions
- Don't go too much into detail on a single component in the beginning
- Got stuck, ask for hints
- Communicate, DON'T THINK IN SILENCE.

## Estimation

## Consistent Hashing

# Case Studies

## S3 Object Storage

## Rate limiter

## Key Value Store

## UID Generator

## URL Shortener

## Web Crawler

## Notification System

## News Feed System

## Chat System

## Search Auto complete system

## Youtube

## Google Drive

## Proximity Service

## Nearby Friends

## Distributed Message Queue

## Monitoring - Metrics/Alert System

## Ad Click Event Aggregation

## Hotel Reservation System

## Distributed Email Service

## Real-time Gaming Leaderboard

## Stock Exchange
