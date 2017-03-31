This page contains a list of the most significant features and bugfixes implemented in the Spring Data [Kay](https://en.wikipedia.org/wiki/Alan_Kay) release train that will *not* be back-ported into [Ingalls](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-Ingalls) service releases.

* M1 - November 23rd, 2016
* M2 - April 3rd, 2017
* M3 - ? (TBD; there may or may not be a M3)
* RC1 - tba
* GA - tba
* SR1 - tba
* SR2 - tba
* SR3 - tba

### Core themes

- Reactive support for MongoDB, Redis and Apache Cassandra.
- Upgrade to Java 8.
- Upgrade to Spring Framework 5.
- Migrate to MongoDB Document API.
- Remove Support for SRP and JRedis drivers in Spring Data Redis.
- Revised blocking and asynchronous Template API for Apache Cassandra.

### Participating modules
1. [Spring Data Build 2.0](#spring-data-build---20)
2. [Spring Data Commons 2.0](#spring-data-commons---20)
3. [Spring Data JPA 2.0](#spring-data-jpa---20)
4. [Spring Data MongoDB 2.0](#spring-data-mongodb---20)
5. [Spring Data Neo4j 5.0](#spring-data-neo4j---50)
6. [Spring Data Solr 3.0](#spring-data-solr---30)
7. [Spring Data Elasticsearch 3.0](#spring-data-elasticsearch---30)
8. [Spring Data Couchbase 3.0](#spring-data-couchbase---30)
9. [Spring Data for Apache Cassandra 2.0](#spring-data-for-apache-cassandra---20)
10. [Spring Data Gemfire 2.0](#spring-data-gemfire---20)
11. [Spring Data Redis 2.0](#spring-data-redis---20)
12. [Spring Data REST 3.0](#spring-data-rest---30)
13. [Spring Data KeyValue 2.0](#spring-data-keyvalue---20)
14. [Spring Data Envers 2.0](#spring-data-envers---20)

### Spring Data Build - 2.0

#### M1


### Spring Data Commons - 2.0

#### M1
- [~~DATACMNS-836~~](https://jira.spring.io/browse/DATACMNS-836) - Add components to support reactive repositories.


### Spring Data JPA - 2.0

#### M1


### Spring Data MongoDB - 2.0

#### M1
- [~~DATAMONGO-1176~~](https://jira.spring.io/browse/DATAMONGO-1176) - Use `org.bson` types instead of `com.mongodb`. 
- [~~DATAMONGO-1444~~](https://jira.spring.io/browse/DATAMONGO-1444) - Reactive support in Spring Data MongoDB.
- [~~DATAMONGO-1509~~](https://jira.spring.io/browse/DATAMONGO-1509) - Write type hint as last element of a Document.

#### M2
- [~~DATAMONGO-1637~~](https://jira.spring.io/browse/DATAMONGO-1637) - Add support for aggregation result streaming.

### Spring Data Neo4j - 5.0

#### M1


### Spring Data Solr - 3.0

#### M1


### Spring Data Elasticsearch - 3.0

#### M1


### Spring Data Couchbase - 3.0

#### M1


### Spring Data for Apache Cassandra - 2.0

#### M1
- [~~DATACASS-292~~](https://jira.spring.io/browse/DATACASS-292) - DATACASS-292
Break Async and Sync operations in `CqlOperations` and `CassandraOperations` into separate interfaces and templates.
- [~~DATACASS-335~~](https://jira.spring.io/browse/DATACASS-335) - Reactive support in Spring Data Cassandra.

#### M2
- [~~DATACASS-330~~](https://jira.spring.io/browse/DATACASS-330) - Add routing capabilities to support per tenant keyspace.
- [~~DATACASS-415~~](https://jira.spring.io/browse/DATACASS-415) - Provide insert methods on TypedIdCassandraRepository.
- [~~DATACASS-416~~](https://jira.spring.io/browse/DATACASS-416) - Add overrides on TypedIdCassandraRepository for methods returning Lists.

### Spring Data Gemfire - 2.0

#### M1


### Spring Data Redis - 2.0

#### M1
- [~~DATAREDIS-525~~](https://jira.spring.io/browse/DATAREDIS-525) - Add support for reactive `RedisConnection` and `RedisOperations`.
- [~~DATAREDIS-567~~](https://jira.spring.io/browse/DATAREDIS-???) - Remove Support for SRP and JRedis.


### Spring Data REST - 3.0

#### M1

#### RC1

### Spring Data KeyValue - 2.0

#### M1


### Spring Data Envers - 2.0

#### M1