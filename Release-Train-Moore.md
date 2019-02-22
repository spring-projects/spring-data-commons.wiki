This page contains a list of the most significant features and bugfixes implemented in the Spring Data [Moore](https://en.wikipedia.org/wiki/Gordon_Moore) release train that will *not* be back-ported into [Lovelace](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-Lovelace) service releases.

* M1 - December 11th, 2018
* M2 - March 7th, 2019
* M3 - April 8th, 2019
* RC1 - May 10th, 2019
* RC2 - May 30th, 2019
* GA - July 4th, 2019

### Core themes

- Revised entity callback API (replacing the application event-based model)
- Spring Data Elasticsearch REST high-level client API support (imperative and reactive)
- Type-safe Kotlin query extensions
- Kotlin Coroutines extensions
- Redis Streams support
- Reactive Querydsl in Spring Data MongoDB
- Optimistic Locking in Spring Data Cassandra
- Drop support for Javaslang (in favor of already existing support for Vavr)
- Improved support for `Streamable` and wrapper types thereof as query method return type
- Introduce Spring Data Relational (as foundation for both JDBC and R2DBC modules)

### External themes

- Inception of Spring Data R2DBC on top of Moore M1
- Spring Data Elasticsearch rewrite

### Participating modules
1. [Spring Data Build 2.2](#spring-data-build---22)
2. [Spring Data Commons 2.2](#spring-data-commons---22)
3. [Spring Data JPA 2.2](#spring-data-jpa---22)
4. [Spring Data MongoDB 2.2](#spring-data-mongodb---22)
5. [Spring Data Neo4j 5.2](#spring-data-neo4j---52)
6. [Spring Data for Apache Solr 4.0](#spring-data-for-apache-solr---40)
7. [Spring Data Elasticsearch 3.2](#spring-data-elasticsearch---32)
8. [Spring Data Couchbase 3.2](#spring-data-couchbase---32)
9. [Spring Data for Apache Cassandra 2.2](#spring-data-for-apache-cassandra---22)
10. [Spring Data Gemfire 2.2](#spring-data-gemfire---22)
11. [Spring Data for Apache Geode 2.2](#spring-data-for-apache-geode---22)
12. [Spring Data Redis 2.2](#spring-data-redis---22)
13. [Spring Data REST 3.2](#spring-data-rest---32)
14. [Spring Data KeyValue 2.2](#spring-data-keyvalue---22)
15. [Spring Data LDAP 2.2](#spring-data-ldap---22)
16. [Spring Data JDBC 1.1](#spring-data-jdbc---11)
17. [Spring Data Envers 2.2](#spring-data-envers---22)

### Spring Data Build - 2.2

#### M1

### Spring Data Commons - 2.2

#### M1
- [~~DATACMNS-1430~~](https://jira.spring.io/browse/DATACMNS-1430) - Support for `Streamable` wrappers as query method return types.
- [~~DATACMNS-1432~~](https://jira.spring.io/browse/DATACMNS-1432), [~~DATACMNS-1433~~](https://jira.spring.io/browse/DATACMNS-1433) - Improved support for `Streamable` as query method return type.
- [~~DATACMNS-1346~~](https://jira.spring.io/browse/DATACMNS-1346) - Added `CrudRepository.findByIdOrNull(…)` Kotlin extension.
- [~~DATACMNS-1434~~](https://jira.spring.io/browse/DATACMNS-1434) - Removed Javaslang support.

### Spring Data JPA - 2.2

#### M1
- [~~DATAJPA-1418~~](https://jira.spring.io/browse/DATAJPA-1418) - Fixes a regression where Hibernate generates inner jons instead of the required left join.
- [~~DATAJPA-1446~~](https://jira.spring.io/browse/DATAJPA-1446) - Prevent memory leak in tests using Spring Data JPA.
- [~~DATAJPA-1449~~](https://jira.spring.io/browse/DATAJPA-1449) - Removed superfluous `Specifications` type.

### Spring Data MongoDB - 2.2

#### M1
- [~~DATAMONGO-1798~~](https://jira.spring.io/browse/DATAMONGO-1798) - Introduce `@MongoId` to customize Id conversion.
- [~~DATAMONGO-2138~~](https://jira.spring.io/browse/DATAMONGO-2138) - Type-safe Kotlin query extension.

### Spring Data Neo4j - 5.2

#### M1
- [~~DATAGRAPH-1158~~](https://jira.spring.io/browse/DATAGRAPH-1158) - Support for Neo4j spatial types.

### Spring Data for Apache Solr - 4.0

#### M1

### Spring Data Elasticsearch - 3.2

#### M1
- [~~DATAES-407~~](https://jira.spring.io/browse/DATAES-407) - Support for the high level REST client.
- [~~DATAES-488~~](https://jira.spring.io/browse/DATAES-488) - `WebClient` based reactive Elasticsearch client.
- [~~DATAES-504~~](https://jira.spring.io/browse/DATAES-504) - Reactive template support via the `ReactiveElasticsearchClient`.

### Spring Data Couchbase - 3.2

#### M1

### Spring Data for Apache Cassandra - 2.2

#### M1

### Spring Data Gemfire - 2.2

#### M1
- [~~SGF-790~~](https://jira.spring.io/browse/SGF-790), [~~SGF-783~~](https://jira.spring.io/browse/SGF-783) - Upgrade to Gemfire 9.6.

### Spring Data for Apache Geode - 2.2

#### M1
- [~~DATAGEODE-148~~](https://jira.spring.io/browse/DATAGEODE-148), [~~DATAGEODE-143~~](https://jira.spring.io/browse/DATAGEODE-143) - Upgrade to Apache Geode 1.7.

### Spring Data Redis - 2.2

#### M1
- [~~DATAREDIS-721~~](https://jira.spring.io/browse/DATAREDIS-721) - Extend `LettuceConnectionProvider` to non-blocking connect.
- [~~DATAREDIS-864~~](https://jira.spring.io/browse/DATAREDIS-864) - Add support for Redis Streams.
- [~~DATAREDIS-873~~](https://jira.spring.io/browse/DATAREDIS-873) - Accept single collection parameter in SetOperations diff/inter/union methods
- [~~DATAREDIS-874~~](https://jira.spring.io/browse/DATAREDIS-874) - Implement accumulate/update methods on `RedisAtomicInteger`, `RedisAtomicLong`, and `RedisAtomicDouble`.

### Spring Data REST - 3.2

#### M1

### Spring Data LDAP - 2.2

#### M1

### Spring Data JDBC - 1.1

#### M1
- [~~DATAJDBC-263~~](https://jira.spring.io/browse/DATAJDBC-263) - Trigger `AfterLoadEvent` for instances created via `@Query`-annotated methods.
- [~~DATAJDBC-266~~](https://jira.spring.io/browse/DATAJDBC-266) - No longer require an id-attribute for one-to-one relationships.
- [~~DATAJDBC-286~~](https://jira.spring.io/browse/DATAJDBC-286), [~~DATAJDBC-273~~](https://jira.spring.io/browse/DATAJDBC-273) - Fix issues with instantiation with constructor arguments
- [~~DATAJDBC-294~~](https://jira.spring.io/browse/DATAJDBC-294) - Properly respect the `NamingStrategy` for id columns in where clauses.

#### M2
- [~~DATAJDBC-324~~](https://jira.spring.io/browse/DATAJDBC-324) - Support for read-only properties. Thanks to Oleksandr Kucher for the PR.
- [~~DATAJDBC-290~~](https://jira.spring.io/browse/DATAJDBC-290) - Allow to specify `ResultSetExtractor` instead of or additionally to a `RowMapper` on query methods.
- [~~DATAJDBC-293~~](https://jira.spring.io/browse/DATAJDBC-293) - Allow to specify a `jdbcOperationsRef` to control which `NamedParameterJdbcTemplate` bean is used when there are multiples available.
- [~~DATAJDBC-282~~](https://jira.spring.io/browse/DATAJDBC-282) - Adds `insert` and `update` methods to the `JdbcAggregateTemplate` which skip the is-new-check and perform the respective action directly. Useful especially for inserting aggregates with a preset id. Thanks to Thomas Lang for the PR.
- [~~DATAJDBC-111~~](https://jira.spring.io/browse/DATAJDBC-282) - Support for embedded entities that get mapped to the same table as the referencing entity. Thanks to Bastian Wilhelm for the PR.

### Spring Data Envers - 2.2

#### M1
- [~~#146~~](spring-projects/spring-data-envers/issues/146) - Avoid failure for empty results of `findRevisions`.
