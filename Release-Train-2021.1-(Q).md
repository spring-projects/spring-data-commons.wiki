This page contains a list of the most significant features and bug fixes implemented in the Spring Data `2021.1` release train that will *not* be back-ported into [`2021.0`](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-2021.0-%28Pascal%29) service releases. 

* M1 - Jul 16, 2021
* M2 - Aug 13, 2021
* M3 - Sept 17, 2021
* RC1 - Oct 14, 2021
* GA - Nov 12, 2021


### Core themes

- Upgrade to Querydsl 5.0
- Improved jMolecules’ `@Identity` ID annotation support
- Deprecated RxJava 2 support in preparation for removal
- Fluent Query API for Querydsl and Query-by-Example
- MongoDB `@DocumentReference`
- MongoDB schema derivation for encrypted fields
- Redis 6.2 support
- Support for streaming large result sets in Spring Data JDBC
- Spring Data JDBC SQL Builder refinements around conditions, `JOIN`s and `SELECT` projections
- MongoDB 5.0 Time Series support
- Support for cyclic mapping in Neo4j projections
- Support for Querydsl in Neo4j


### Participating modules
1. [Spring Data Build 2.6](#spring-data-build---26)
2. [Spring Data Commons 2.6](#spring-data-commons---26)
3. [Spring Data JPA 2.6](#spring-data-jpa---26)
4. [Spring Data MongoDB 3.3](#spring-data-mongodb---33)
5. [Spring Data Neo4j 6.2](#spring-data-neo4j---62)
6. [Spring Data Elasticsearch 4.3](#spring-data-elasticsearch---43)
7. [Spring Data Couchbase 4.3](#spring-data-couchbase---43)
8. [Spring Data for Apache Cassandra 3.3](#spring-data-for-apache-cassandra---33)
9. [Spring Data for Apache Geode 2.6](#spring-data-for-apache-geode---26)
10. [Spring Data Redis 2.6](#spring-data-redis---26)
11. [Spring Data REST 3.6](#spring-data-rest---36)
12. [Spring Data KeyValue 2.6](#spring-data-keyvalue---26)
13. [Spring Data LDAP 2.6](#spring-data-ldap---26)
14. [Spring Data JDBC 2.3](#spring-data-jdbc---23)
15. [Spring Data R2DBC 1.4](#spring-data-r2dbc---14)
16. [Spring Data Envers 2.6](#spring-data-envers---26)

### Spring Data Build - 2.6

#### M1

#### M2

### Spring Data Commons - 2.6

#### M1

#### M2

### Spring Data JPA - 2.6

#### M1

- [~~#1959~~](https://github.com/spring-projects/spring-data-jpa/issues/1959) - `REF_CURSOR` support for stored procedures.

#### M2

### Spring Data MongoDB - 3.3

#### M1

See: [3.3.0-M1 Release Notes](https://github.com/spring-projects/spring-data-mongodb/releases/tag/3.3.0-M1)

- Add support for creating time series collection. [#3731](https://github.com/spring-projects/spring-data-mongodb/issues/3731)
- Add support for flexible document references. [#3602](https://github.com/spring-projects/spring-data-mongodb/issues/3602)
- Add support for Wildcard Indexes [#3225](https://github.com/spring-projects/spring-data-mongodb/issues/3225)

#### M2

See: [3.3.0-M2 Release Notes](https://github.com/spring-projects/spring-data-mongodb/releases/tag/3.3.0-M2)

#### M3

See: [3.3.0-M3 Release Notes](https://github.com/spring-projects/spring-data-mongodb/releases/tag/3.3.0-M3)

- Add configuration support for MongoDB ServerApiVersion [#3820](https://github.com/spring-projects/spring-data-mongodb/issues/3820)
- Add support for deriving json schema for encrypted properties. [#3800](https://github.com/spring-projects/spring-data-mongodb/issues/3800)

### RC1

### Spring Data Neo4j - 6.2

#### M1

#### M2

### Spring Data Elasticsearch - 4.3

#### M1

- [~~#1767~~](https://github.com/spring-projects/spring-data-elasticsearch/issues/1767) - DynamicMapping annotation should be applicable to any object field. 
- [~~#1454~~](https://github.com/spring-projects/spring-data-elasticsearch/issues/1454) - Allow disabling TypeHints. 
- [~~#1787~~](https://github.com/spring-projects/spring-data-elasticsearch/issues/1787) - Search with MoreLikeThisQuery should use Pageable. 
- [~~#1792~~](https://github.com/spring-projects/spring-data-elasticsearch/issues/1792) - Upgrade to Elasticsearch 7.12.1. 
- [~~#1800~~](https://github.com/spring-projects/spring-data-elasticsearch/issues/1800) - Improve handling of immutable classes. 
- [~~#1255~~](https://github.com/spring-projects/spring-data-elasticsearch/issues/1255) - Add pipeline aggregations to NativeSearchQuery. 
- [~~#1816~~](https://github.com/spring-projects/spring-data-elasticsearch/issues/1816) - Allow runtime_fields to be defined in the index mapping. 
- [~~#1831~~](https://github.com/spring-projects/spring-data-elasticsearch/issues/1831) - Upgrade to Elasticsearch 7.13.0. 
- [~~#1839~~](https://github.com/spring-projects/spring-data-elasticsearch/issues/1839) - Upgrade to Elasticsearch 7.13.1. 
- [~~#1862~~](https://github.com/spring-projects/spring-data-elasticsearch/issues/1862) - Add native support for range field types by using a range object.
- [~~#1864~~](https://github.com/spring-projects/spring-data-elasticsearch/issues/1864) - Upgrade to Elasticsearch 7.13.3. 

#### M2

#### M3
- [~~#1917~~](https://github.com/spring-projects/spring-data-elasticsearch/issues/1917) - Fix @Query method implementation for unpaged queries. 
- [~~#1926~~](https://github.com/spring-projects/spring-data-elasticsearch/issues/1926) - Change mapping of connectionRequestTimeout to ConnPool leaseTimeout. 
- [~~#1892~~](https://github.com/spring-projects/spring-data-elasticsearch/issues/1892) - Upgrade to Elasticsearch 7.14. 

#### RC1
- [~~#1938~~](https://github.com/spring-projects/spring-data-elasticsearch/issues/1938) - Add @QueryAnnotation meta annotation to @Query. 
- [~~#1941~~](https://github.com/spring-projects/spring-data-elasticsearch/issues/1941) - Upgrade to Elasticsearch 7.15.0. 
- [~~#1909~~](https://github.com/spring-projects/spring-data-elasticsearch/issues/1909) - Add repository search for nullable or empty properties.. 
- [~~#1950~~](https://github.com/spring-projects/spring-data-elasticsearch/issues/1950) - AbstractElasticsearchTemplate.searchForStream use Query scrolltime. 
- [~~#1945~~](https://github.com/spring-projects/spring-data-elasticsearch/issues/1945) - Enable custom converters for single fields . 
- [~~#1911~~](https://github.com/spring-projects/spring-data-elasticsearch/issues/1911) - Supply a custom Sort.Order providing Elasticsearch specific parameters. 
- [~~#769~~](https://github.com/spring-projects/spring-data-elasticsearch/issues/769) - Support for field exclusion from source. 

#### GA
- [~~#1971~~](https://github.com/spring-projects/spring-data-elasticsearch/issues/1971) - Add possibility to define runtime fields in a search request.
- [~~#1974~~](https://github.com/spring-projects/spring-data-elasticsearch/issues/1974) - Query setScrollTime not working on reactive search.
- [~~#1978~~](https://github.com/spring-projects/spring-data-elasticsearch/issues/1978) - Set RefreshPolicy parameter to the ElasticRestTemplate copy.

### Spring Data Couchbase - 4.3

#### M1

#### M2

### Spring Data for Apache Cassandra - 3.3

#### M1

#### M2

### Spring Data for Apache Geode - 2.6

#### M1

#### M2

### Spring Data Redis - 2.6

#### M1

See: [2.6.0-M1 Release Notes](https://github.com/spring-projects/spring-data-redis/releases/tag/2.6.0-M1)

- Redis 6.2 Command support
- Redis Cache writer clean performance optimization  [#1721](https://github.com/spring-projects/spring-data-redis/issues/1721)

#### M2

See: [2.6.0-M2 Release Notes](https://github.com/spring-projects/spring-data-redis/releases/tag/2.6.0-M2)

#### M3

See: [2.6.0-M3 Release Notes](https://github.com/spring-projects/spring-data-redis/releases/tag/2.6.0-M3)

- Enable ReactiveRedisTemplate for multi-tenancy usage [#2145](https://github.com/spring-projects/spring-data-redis/issues/2145)

### Spring Data KeyValue - 2.6

#### M1

#### M2

### Spring Data REST - 3.6

#### M1

#### M2

### Spring Data LDAP - 2.6

#### M1

#### M2

### Spring Data JDBC - 2.3

#### M1

- [~~#578~~](https://github.com/spring-projects/spring-data-jdbc/issues/578) - Support for streaming large result sets.
- [~~#974~~](https://github.com/spring-projects/spring-data-jdbc/issues/974) - Better support for `java.time` types.
- [~~#935~~](https://github.com/spring-projects/spring-data-jdbc/issues/935) - Dialects register database dependent custom conversions.
- [~~#987~~](https://github.com/spring-projects/spring-data-jdbc/issues/987) - Support for `AggregateReference` in query derivation.

#### M2

- [~~#920~~](https://github.com/spring-projects/spring-data-jdbc/issues/987) - The Postgres dialect now consideres `PGobject` a simple type.

### Spring Data R2DBC - 1.4

#### M1

#### M2

### Spring Data Envers - 2.6

#### M1

#### M2
