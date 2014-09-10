This page contains a list of the most significant features and bugfixes implemented in the Spring Data Evans release train that will *not* be back-ported into Dijkstra service releases.

* M1 - July 10th, 2014
* RC1 - August 13th, 2014
* GA - CW 36, 2014

### Core themes

* Upgrade to Spring 4.0 as dependency baseline (previously Spring 3.2).
* Support for MongoDB 2.6 features.
* Support for SpEL support in queries (JPA).
* Upgrade to recent Solr Version (keep source 1.6 compliant).
* Moving to Asciidoctor for reference documentation.
* Improved multi-store setup.
* Support for custom implementations in CDI extensions.

### Participating modules
1. [Spring Data Build 1.5](#spring-data-build---15)
2. [Spring Data Commons 1.9](#spring-data-commons---19)
3. [Spring Data JPA 1.7](#spring-data-jpa---17)
4. [Spring Data MongoDB 1.6](#spring-data-mongodb---16)
5. [Spring Data Neo4j 3.2](#spring-data-neo4j---32)
6. [Spring Data Solr 1.3](#spring-data-solr---13)
7. [Spring Data Elasticsearch 1.1](#spring-data-elasticsearch---11)
8. [Spring Data Couchbase 1.2](#spring-data-couchbase---12)
9. [Spring Data Cassandra 1.1](#spring-data-cassandra---11)
10. [Spring Data Gemfire 1.5](#spring-data-gemfire---15)
11. [Spring Data Redis 1.4](#spring-data-redis---14)
12. [Spring Data REST 2.2](#spring-data-rest---22)

### Spring Data Build - 1.5
#### M1

- [~~#94~~](https://github.com/spring-projects/spring-data-build/issues/77) - Upgrade Spring baseline to 4.0.6.
- [~~#77~~](https://github.com/spring-projects/spring-data-build/issues/77) - Upgrade Spring baseline to 4.0.5.
- [~~#83~~](https://github.com/spring-projects/spring-data-build/issues/83)/[~~#90~~](https://github.com/spring-projects/spring-data-build/issues/90) - Upgrade to Querydsl 3.4.0.

#### RC1

- [~~#97~~](https://github.com/spring-projects/spring-data-build/issues/97) - Infrastructure for building the reference documentation from Asciidoctor.
- [~~#90~~](https://github.com/spring-projects/spring-data-build/issues/90) - Upgrade to Querydsl 3.4.2.

#### GA
- [~~#104~~](https://github.com/spring-projects/spring-data-build/issues/104) - Upgrade to Querydsl 3.4.3.

### Spring Data Commons - 1.9
#### M1

- [~~DATACMNS-516~~](https://jira.spring.io/browse/DATACMNS-516) - Support for deriving limiting queries like `findTop10By...`
- [~~DATACMNS-532~~](https://jira.spring.io/browse/DATACMNS-532) - Support for Java 8 default methods on repository methods.
- [~~DATACMNS-535~~](https://jira.spring.io/browse/DATACMNS-535) - Upgraded build to Java 7 (retaining Java 6 compatibility).

#### RC1

- [~~DATACMNS-526~~](https://jira.spring.io/browse/DATACMNS-526) - Improve multi-store behavior.
- [~~DATACMNS-557~~](https://jira.spring.io/browse/DATACMNS-557) - Support for custom implementations in CDI repositories.
- [~~DATACMNS-551~~](https://jira.spring.io/browse/DATACMNS-551) - Move to Asciidoctor for reference documentation.

#### GA
- [~~DATACMNS-571~~](https://jira.spring.io/browse/DATACMNS-571) - Move to JDK 8 for building.

### Spring Data JPA - 1.7
#### M1

- [~~DATAJPA-564~~](https://jira.spring.io/browse/DATAJPA-564) - Support for SpEL based parameter expressions in repository queries.
- [~~DATAJPA-506~~](https://jira.spring.io/browse/DATAJPA-506) - Support for `Blob`-to-`byte[]` conversion.

#### RC1

- [~~DATAJPA-574~~](https://jira.spring.io/browse/DATAJPA-574) - Support for query hints and lock modes on `QueryDslPredicateExecutor` implementation.
- [~~DATAJPA-579~~](https://jira.spring.io/browse/DATAJPA-579) - Adapt to new multi-store configuration.
- [~~DATAJPA-580~~](https://jira.spring.io/browse/DATAJPA-580) - Move to Asciidoctor for reference documentation.
- [~~DATAJPA-584~~](https://jira.spring.io/browse/DATAJPA-584) - Support for custom implementations in CDI repositories.

### Spring Data MongoDB - 1.6
#### M1

- [~~DATAMONGO-850~~](https://jira.spring.io/browse/DATAMONGO-850) - Support for `{$text : { $search : "full text search" } }`.
- [~~DATAMONGO-975~~](https://jira.spring.io/browse/DATAMONGO-975) - Enhanced support for MongoDB 2.6 features in aggregation framework.

#### RC1

- [~~DATAMONGO-973~~](https://jira.spring.io/browse/DATAMONGO-973) - Support for full-text search in derived repository queries.
- [~~DATAMONGO-993~~](https://jira.spring.io/browse/DATAMONGO-993) - Support for system variables in aggregation framework.
- [~~DATAMONGO-1009~~](https://jira.spring.io/browse/DATAMONGO-1009) - Adapt to new multi-store configuration.
- [~~DATAMONGO-1015~~](https://jira.spring.io/browse/DATAMONGO-1015) - Move to Asciidoctor for reference documentation.
- [~~DATAMONGO-1017~~](https://jira.spring.io/browse/DATAMONGO-1017) - Support for custom implementations in CDI repositories.
- [~~DATAMONGO-1024~~](https://jira.spring.io/browse/DATAMONGO-1024) - Upgrade to MongoDB Java driver 2.13.3.

### Spring Data Neo4j - 3.2
#### RC1

- [~~DATAGRAPH-492~~](https://jira.spring.io/browse/DATAGRAPH-492) - Adapt to deprecations in Spring Data Commons.
- [~~DATAGRAPH-500~~](https://jira.spring.io/browse/DATAGRAPH-500) - Support for custom implementations in CDI repositories.

### Spring Data Solr - 1.3
#### M1

- [~~DATASOLR-72~~](https://jira.spring.io/browse/DATASOLR-72) - Support for automatic schema creation
- [~~DATASOLR-162~~](https://jira.spring.io/browse/DATASOLR-162) - Deep pagination support.

#### RC1

- [~~DATASOLR-184~~](https://jira.spring.io/browse/DATASOLR-184) - Improve multi-store behavior.
- [~~DATASOLR-186~~](https://jira.spring.io/browse/DATASOLR-186) - Support for obtaining `Slice`.
- [~~DATASOLR-187~~](https://jira.spring.io/browse/DATASOLR-187) - Support for custom implementations in CDI repositories.

### Spring Data Elasticsearch - 1.1
#### M1

- [~~DATAES-94~~](https://jira.spring.io/browse/DATASOLR-94) - Upgrade to Elasticsearch 1.2 (requires Java 7).
- [~~DATAES-96~~](https://jira.spring.io/browse/DATASOLR-96) - Aggregation support in `ElasticsearchTemplate`.

#### RC1

- [~~DATAES-89~~](https://jira.spring.io/browse/DATAES-89) - Support for geo-location queries.
- [~~DATAES-114~~](https://jira.spring.io/browse/DATAES-114) - Move to Asciidoctor for reference documentation.

### Spring Data Couchbase - 1.2
#### RC1

- [~~DATACOUCH-100~~](https://jira.spring.io/browse/DATACOUCH-100) - Move to Asciidoctor for reference documentation.

### Spring Data Cassandra - 1.1
#### RC1

- [~~DATACASS-150~~](https://jira.spring.io/browse/DATACASS-150) - Move to Asciidoctor for reference documentation.

### Spring Data Gemfire - 1.5
#### M1

- [~~SGF-294~~](https://jira.spring.io/browse/SGF-294) - Enable `GatewayReceiver`s and `GatewaySender`s to be started manually.

#### RC1
- [~~SGF-305~~](https://jira.spring.io/browse/SGF-305) - Move to Asciidoctor for reference documentation.

### Spring Data Redis - 1.4
#### M1

- [~~DATAREDIS-314~~](https://jira.spring.io/browse/DATAREDIS-314) - Support for `SCAN` commands.

#### RC1

- [~~DATAREDIS-324~~](https://jira.spring.io/browse/DATAREDIS-324) - Add support to configure [Sentinels](http://redis.io/topics/sentinel) for obtaining connection to current master node.
- [~~DATAREDIS-330~~](https://jira.spring.io/browse/DATAREDIS-330) - Add support for `SENTINEL` commands.

### Spring Data REST - 2.2
#### M1

- [~~DATAREST-317~~](https://jira.spring.io/browse/DATAREST-317) - Support for excerpt projections.
- [~~DATAREST-348~~](https://jira.spring.io/browse/DATAREST-348) - Support for dedicated PATCH media types (`application/json-patch+json`, `application/merge-patch+json`).
- [~~DATAREST-330~~](https://jira.spring.io/browse/DATAREST-330) - Support for HEAD requests.
- [~~DATAREST-333~~](https://jira.spring.io/browse/DATAREST-333) - Support for OPTIONS requests.
- [~~DATAREST-230~~](https://jira.spring.io/browse/DATAREST-230) - Support for serving [ALPS](http://alps.io) documents.

#### RC1
- [~~DATAREST-346~~](https://jira.spring.io/browse/DATAREST-346) - Move to Asciidoctor for reference documentation.