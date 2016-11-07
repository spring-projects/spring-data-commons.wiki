This page contains a list of the most significant features and bugfixes implemented in the Spring Data [Kay](https://en.wikipedia.org/wiki/Alan_Kay) release train that will *not* be back-ported into [Ingalls](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-Ingalls) service releases.

* M1 - November, 11th 2016
* M2 - Januar, 4th 2017
* RC1 - March, 20th 2017
* GA - tba
* SR1 - tba
* SR2 - tba
* SR3 - tba

### Core themes

- Reactive support for MongoDB, Redis and Apache Cassandra.
- Upgrade to Java 8 API.
- Migrate to MongoDB Document API.
- Remove spr and JRedis drivers in Spring Data Redis.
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
9. [Spring Data for Apache Cassandra 2.0](#spring-data-cassandra---20)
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
requests.

### Spring Data JPA - 2.0

#### M1


### Spring Data MongoDB - 2.0

#### M1
- [~~DATAMONGO-1176~~](https://jira.spring.io/browse/DATAMONGO-1176) - Use org.bson types instead of com.mongodb. 
- [~~DATAMONGO-1444~~](https://jira.spring.io/browse/DATAMONGO-1444) - Reactive support in Spring Data MongoDB.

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
- [~~DATACASS-335~~](https://jira.spring.io/browse/DATACASS-335) - Reactive support in Spring Data Cassandra.


### Spring Data Gemfire - 1.9

#### M1
- [~~SGF-492~~](https://jira.spring.io/browse/SGF-492) - Enhanced Java-based configuration support.
- [~~SGF-496~~](https://jira.spring.io/browse/SGF-499) - Upgrade to GemFire 8.2.1.
- [~~SGF-499~~](https://jira.spring.io/browse/SGF-499) - Destroy Pools before Client Regions.
- [~~SGF-504~~](https://jira.spring.io/browse/SGF-504) - Support for multiple SD modules on classpath.


### Spring Data Redis - 1.8

#### M1
- [~~DATAREDIS-438~~](https://jira.spring.io/browse/DATAREDIS-438) - Add support for geo commands.
- [~~DATAREDIS-471~~](https://jira.spring.io/browse/DATAREDIS-471) - Incremental updates for Redis KeyValue Template.
- [~~DATAREDIS-503~~](https://jira.spring.io/browse/DATAREDIS-503) - Add HashMapper implementation based on MappingRedisConverter.
- [~~DATAREDIS-523~~](https://jira.spring.io/browse/DATAREDIS-523) - Read back TTL into property.


### Spring Data REST - 2.6

#### M1
- [~~DATAREST-848~~](https://jira.spring.io/browse/DATAREST-848) - Upgrade to the latest HAL browser.
- [~~DATAREST-837~~](https://jira.spring.io/browse/DATAREST-837) - Move `ResourceProcessor` invoking infrastructure to Spring HATEOAS.
- [~~DATAREST-840~~](https://jira.spring.io/browse/DATAREST-840) - Make sure Jackson `HandlerInstantiator` can use Spring dependency injection.

#### RC1
- [~~DATAREST-573~~](https://jira.spring.io/browse/DATAREST-573) - Support for CORS configuration.

### Spring Data KeyValue - 1.2

#### M1



### Spring Data Envers - 1.1

#### M1