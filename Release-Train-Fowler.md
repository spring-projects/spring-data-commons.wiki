This page contains a list of the most significant features and bugfixes implemented in the Spring Data Evans release train that will *not* be back-ported into [Evans](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-Evans) service releases.

* M1 - CW 43, 2014
* RC1 - CW 47, 2014
* GA - CW 51, 2014

### Core themes

* `Slice` API on default repository interfaces.
* _Spring Data GemFire_ support of GemFire 8.

### Participating modules
1. [Spring Data Build 1.6](#spring-data-build---16)
2. [Spring Data Commons 1.10](#spring-data-commons---110)
3. [Spring Data JPA 1.8](#spring-data-jpa---18)
4. [Spring Data MongoDB 1.7](#spring-data-mongodb---17)
5. [Spring Data Neo4j 3.3](#spring-data-neo4j---33)
6. [Spring Data Solr 1.4](#spring-data-solr---14)
7. [Spring Data Elasticsearch 1.2](#spring-data-elasticsearch---12)
8. [Spring Data Couchbase 1.3](#spring-data-couchbase---13)
9. [Spring Data Cassandra 1.2](#spring-data-cassandra---12)
10. [Spring Data Gemfire 1.6](#spring-data-gemfire---16)
11. [Spring Data Redis 1.5](#spring-data-redis---15)
12. [Spring Data REST 2.3](#spring-data-rest---23)

### Spring Data Build - 1.6

### Spring Data Commons - 1.10

#### M1
- [DATACMNS-541](https://jira.spring.io/browse/DATACMNS-541) - Support for `Slice` in QueryDslPredicateExecutor.
- [DATACMNS-578](https://jira.spring.io/browse/DATACMNS-578) - Improve entity instantiation using byte-code generation.
- [DATACMNS-525](https://jira.spring.io/browse/DATACMNS-525) - Support for `Map` based Repositories.

### Spring Data JPA - 1.8

### Spring Data MongoDB - 1.7

#### M1
- [DATAMONGO-1075](https://jira.spring.io/browse/DATAMONGO-1075) - Improve support for contains on collection like properties.
- [DATAMONGO-1092](https://jira.spring.io/browse/DATAMONGO-1092) - Ensure compatibility with MongoDB 2.8.0.rc0 and java driver 2.13.0-rc0.

### Spring Data Neo4j - 3.3

### Spring Data Solr - 1.4

- [DATASOLR-95](https://jira.spring.io/browse/DATASOLR-95) - Add support for realtime get (kudos [@franciscospaeth](https://github.com/franciscospaeth))
- [DATASOLR-147](https://jira.spring.io/browse/DATASOLR-147) - Upgrade to Solr 4.10.1 (requires Java 7)
- [DATASOLR-160](https://jira.spring.io/browse/DATASOLR-160) - Add Support to Stats for Fields (kudos [@franciscospaeth](https://github.com/franciscospaeth))
- [DATASOLR-163](https://jira.spring.io/browse/DATASOLR-163) - Ensure mapping context gets exposed for spring-data-rest.


### Spring Data Elasticsearch - 1.2

#### M1

- [DATAES-94](https://jira.spring.io/browse/DATAES-94) - upgrade to latest elasticsearch 1.3.4 driver.
- [DATAES-76](https://jira.spring.io/browse/DATAES-76) - Add support for mapping generation of inherited fields.

### Spring Data Couchbase - 1.3

### Spring Data Cassandra - 1.2

### Spring Data Gemfire - 1.6

#### M1
- [SGF-291](https://jira.spring.io/browse/SGF-291) - Full support for GemFire 8.

### Spring Data Redis - 1.5

### Spring Data REST - 2.3

#### M1
- [DATAREST-160](https://jira.spring.io/browse/DATAREST-160) - Direct support for JPA `@Version` or similar alternative.