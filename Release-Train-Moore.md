This page contains a list of the most significant features and bugfixes implemented in the Spring Data [Moore](https://en.wikipedia.org/wiki/Gordon_Moore) release train that will *not* be back-ported into [Lovelace](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-Lovelace) service releases.

* M1 - December 11th, 2018
* M2 - March 7th, 2019
* M3 - April 8th, 2019
* M4 - May 10th, 2019
* RC1 - Jun 14th, 2019
* RC2 - August 5th, 2019
* RC3 - September 6th, 2019
* GA - September 30th, 2019
* OSS Support until: October 2020
* End of Life: July 2021

### Core themes

- Revised entity callback API (complementing the application event-based model)
- Spring Data Elasticsearch REST high-level client API support (imperative and reactive)
- Type-safe Kotlin query extensions
- Kotlin Coroutines extensions
- Redis Streams support
- Reactive Querydsl in Spring Data MongoDB
- Reactive Transaction Manager support in Spring Data MongoDB
- Optimistic Locking and Auditing in Spring Data Cassandra
- Drop support for Javaslang (in favor of already existing support for Vavr)
- Improved support for `Streamable` and wrapper types thereof as query method return type
- Introduce Spring Data Relational (as a foundation for both JDBC and R2DBC modules)

### External themes

- Inception of Spring Data R2DBC on top of Moore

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

#### M2
- [~~DATACMNS-1470~~](https://jira.spring.io/browse/DATACMNS-1470) - Upgrade to Spring HATEOAS 1.0.
- [~~DATACMNS-1439~~](https://jira.spring.io/browse/DATACMNS-1439) - Use `Introsepctor.uncapitalize(…)` to generate implementation class bean names.
- [~~DATACMNS-1476~~](https://jira.spring.io/browse/DATACMNS-1476) - Add `Slice.nextOrLastPageable()`/`….previousOrFirstPageable()`.
- [~~DATACMNS-1081~~](https://jira.spring.io/browse/DATACMNS-1081) - Querydsl support for reactive repositories.
- [~~DATACMNS-1471~~](https://jira.spring.io/browse/DATACMNS-1471) - Upgrade to Vavr 0.10.
- [~~DATACMNS-1447~~](https://jira.spring.io/browse/DATACMNS-1447) - Add collector methods to `Streamable`.

#### M3
- [~~DATACMNS-1499~~](https://jira.spring.io/browse/DATACMNS-1499) - Add convenience factory methods to `Range`.

#### RC1

- [~~DATACMNS-1467~~](https://jira.spring.io/browse/DATACMNS-1467) - Introduce [EntityCallback](https://github.com/spring-projects/spring-data-commons/blob/master/src/main/asciidoc/entity-callbacks.adoc) API

### Spring Data JPA - 2.2

#### M1
- [~~DATAJPA-1418~~](https://jira.spring.io/browse/DATAJPA-1418) - Fixes a regression where Hibernate generates inner jons instead of the required left join.
- [~~DATAJPA-1446~~](https://jira.spring.io/browse/DATAJPA-1446) - Prevent memory leak in tests using Spring Data JPA.
- [~~DATAJPA-1449~~](https://jira.spring.io/browse/DATAJPA-1449) - Removed superfluous `Specifications` type.

#### RC1
- [~~DATAJPA-707~~](https://jira.spring.io/browse/DATAJPA-707) - Support for multiple OUT parameters of stored procedures.

### Spring Data MongoDB - 2.2

#### M1
- [~~DATAMONGO-1798~~](https://jira.spring.io/browse/DATAMONGO-1798) - Introduce `@MongoId` to customize Id conversion.
- [~~DATAMONGO-2138~~](https://jira.spring.io/browse/DATAMONGO-2138) - Type-safe Kotlin query extension.

#### M2
- [~~DATAMONGO-2072~~](https://jira.spring.io/browse/DATAMONGO-2072) - Support for `Range` in derived repository query methods using `between`.
- [~~DATAMONGO-2209~~](https://jira.spring.io/browse/DATAMONGO-2209) - Support for Kotlin Coroutines.
- [~~DATAMONGO-2215~~](https://jira.spring.io/browse/DATAMONGO-2215) - Support for array filters in `Update`.
- [~~DATAMONGO-2054~~](https://jira.spring.io/browse/DATAMONGO-2054) - Support for `$[]` operators in `Update`.
- [~~DATAMONGO-2198~~](https://jira.spring.io/browse/DATAMONGO-2198) - Upgrade to MongoDB Java driver 3.10.
- [~~DATAMONGO-2195~~](https://jira.spring.io/browse/DATAMONGO-2195) - `MongoTemplate.remove(…)` now considers optimistic locking version.
- [~~DATAMONGO-2077~~](https://jira.spring.io/browse/DATAMONGO-2077) - SpEL support for aggregations introduced in MongoDB 3.6 and 4.0.
- [~~DATAMONGO-2188~~](https://jira.spring.io/browse/DATAMONGO-2188) - Configuration option to enable / disable automatic index creation.
- [~~DATAMONGO-1855~~](https://jira.spring.io/browse/DATAMONGO-1855) - Reactive GridFS support.
- [~~DATAMONGO-2182~~](https://jira.spring.io/browse/DATAMONGO-2182) - Querydsl support for reactive repositories.

#### M3
- [~~DATAMONGO-1783~~](https://jira.spring.io/browse/DATAMONGO-1783) - Apply` Query.skip`/`limit` options to `CountOptions`.
- [~~DATAMONGO-1849~~](https://jira.spring.io/browse/DATAMONGO-1849) - Generate `$jsonSchema` out of domain type meta information.
- [~~DATAMONGO-2212~~](https://jira.spring.io/browse/DATAMONGO-2212) - Add support for SpEL expression in `@Indexed`.
- [~~DATAMONGO-2248~~](https://jira.spring.io/browse/DATAMONGO-2248) - Remove cross-store module.
- [~~DATAMONGO-2254~~](https://jira.spring.io/browse/DATAMONGO-2254) - Upgrade MongoDB Java driver to 3.10.2.
- [~~DATAMONGO-2255~~](https://jira.spring.io/browse/DATAMONGO-2255) - Add Coroutines `Flow` extensions.

#### M4
- [~~DATAMONGO-1854~~](https://jira.spring.io/browse/DATAMONGO-1854) - Add annotation-based Collation support.
- [~~DATAMONGO-2265~~](https://jira.spring.io/browse/DATAMONGO-2265) - Add `ReactiveMongoTransactionManager`.
- [~~DATAMONGO-2268~~](https://jira.spring.io/browse/DATAMONGO-2268) - Upgrade to MongoDB Java Driver 3.11.0-beta3.

#### RC1
- [~~DATAMONGO-1183~~](https://jira.spring.io/browse/DATAMONGO-1183) - Hash index support
- [~~DATAMONGO-2153~~](https://jira.spring.io/browse/DATAMONGO-2153) - Aggregation pipeline support via annotated repository methods.
- [~~DATAMONGO-2261~~](https://jira.spring.io/browse/DATAMONGO-2261) - Use Entity Callback API for before-save operations.

#### RC2
- [~~DATAMONGO-2089~~](https://jira.spring.io/browse/DATAMONGO-2089) - Add fluent API for ChangeStreams.
- [~~DATAMONGO-2200~~](https://jira.spring.io/browse/DATAMONGO-2200) - Derive fields for aggregation `$project` stage from a given type.


### Spring Data Neo4j - 5.2

#### M1
- [~~DATAGRAPH-1158~~](https://jira.spring.io/browse/DATAGRAPH-1158) - Support for Neo4j spatial types.

#### M2
- [~~DATAGRAPH-1197~~](https://jira.spring.io/browse/DATAGRAPH-1197) - Support for exists projection in repositories.
- [~~DATAGRAPH-1199~~](https://jira.spring.io/browse/DATAGRAPH-1199) - Introduce `@ExistsQuery` shortcut annotation.
- [~~DATAGRAPH-1161~~](https://jira.spring.io/browse/DATAGRAPH-1161) - Upgrade to Neo4j OGM 3.2.

### Spring Data for Apache Solr - 4.0

#### M1

### Spring Data Elasticsearch - 3.2

#### M1
- [~~DATAES-407~~](https://jira.spring.io/browse/DATAES-407) - Support for the high level REST client.
- [~~DATAES-488~~](https://jira.spring.io/browse/DATAES-488) - `WebClient` based reactive Elasticsearch client.
- [~~DATAES-504~~](https://jira.spring.io/browse/DATAES-504) - Reactive template support via the `ReactiveElasticsearchClient`.
- [~~DATAES-521~~](https://jira.spring.io/browse/DATAES-521) - Remove specific repository implementations for `UUID` and `Number`s.

#### M2
- [~~DATAES-510~~](https://jira.spring.io/browse/DATAES-510) - Support for reactive scrolling.
- [~~DATAES-519~~](https://jira.spring.io/browse/DATAES-519) - Support for reactive repositories.

#### M4
- [~~DATAES-569~~](https://jira.spring.io/browse/DATAES-569) - Add index operations to reactive Elasticsearch client.
- [~~DATAES-575~~](https://jira.spring.io/browse/DATAES-575) - Upgrade to Elasticsearch 6.7.2.

### Spring Data Couchbase - 3.2

#### M1

### Spring Data for Apache Cassandra - 2.2

#### M2
- [~~DATACASS-627~~](https://jira.spring.io/browse/DATACASS-627) - Support for `Range` in derived repository query methods using `between`.
- [~~DATACASS-575~~](https://jira.spring.io/browse/DATACASS-575) - Support for conditions in lightweight transactions.
- [~~DATACASS-576~~](https://jira.spring.io/browse/DATACASS-576) - Support optimistic locking.
- [~~DATACASS-632~~](https://jira.spring.io/browse/DATACASS-632) - Support for Kotlin Coroutines.
- [~~DATACASS-623~~](https://jira.spring.io/browse/DATACASS-623) - Support for read-only properties.

#### M3
- [~~DATACASS-648~~](https://jira.spring.io/browse/DATACASS-648) - Add Coroutines `Flow` extensions.

#### RC1
- [~~DATACASS-4~~](https://jira.spring.io/browse/DATACASS-4) - Implement Auditing.
- [~~DATACASS-618~~](https://jira.spring.io/browse/DATACASS-618) - Add support for entity updates before save using `EntityCallbacks`.

#### RC2
- [~~DATACASS-454~~](https://jira.spring.io/browse/DATACASS-454) - Extend `@Query` to declare idempotent CQL queries.
- [~~DATACASS-611~~](https://jira.spring.io/browse/DATACASS-611) - Add query derivation for delete queries.

### Spring Data Gemfire - 2.2

#### M1
- [~~SGF-790~~](https://jira.spring.io/browse/SGF-790), [~~SGF-783~~](https://jira.spring.io/browse/SGF-783) - Upgrade to Gemfire 9.6.

#### M2
- [~~SGF-809~~](https://jira.spring.io/browse/SGF-809) - Upgrade to Pivotal Gemfire 9.7.

#### RC1
- [~~SGF-852~~](https://jira.spring.io/browse/SGF-852) & [~~SGF-848~~](https://jira.spring.io/browse/SGF-848) - Enhanced SSL support and dynamic client port configuration.

### Spring Data for Apache Geode - 2.2

#### M1
- [~~DATAGEODE-148~~](https://jira.spring.io/browse/DATAGEODE-148), [~~DATAGEODE-143~~](https://jira.spring.io/browse/DATAGEODE-143) - Upgrade to Apache Geode 1.7.

#### M2
- [~~DATAGEODE-160~~](https://jira.spring.io/browse/DATAGEODE-160) - Upgrade to Apache Geode 1.8.

### Spring Data Redis - 2.2

#### M1
- [~~DATAREDIS-721~~](https://jira.spring.io/browse/DATAREDIS-721) - Extend `LettuceConnectionProvider` to non-blocking connect.
- [~~DATAREDIS-864~~](https://jira.spring.io/browse/DATAREDIS-864) - Add support for Redis Streams.
- [~~DATAREDIS-873~~](https://jira.spring.io/browse/DATAREDIS-873) - Accept single collection parameter in SetOperations diff/inter/union methods
- [~~DATAREDIS-874~~](https://jira.spring.io/browse/DATAREDIS-874) - Implement accumulate/update methods on `RedisAtomicInteger`, `RedisAtomicLong`, and `RedisAtomicDouble`.

#### M2
- [~~DATAREDIS-937~~](https://jira.spring.io/browse/DATAREDIS-937) - Support for Kotlin Coroutines.
- [~~DATAREDIS-749~~](https://jira.spring.io/browse/DATAREDIS-749) - Upgrade to Jedis 3.0.

#### M3
- [~~DATAREDIS-794~~](https://jira.spring.io/browse/DATAREDIS-749) - Improve `JedisClusterConnection` topology caching.

### Spring Data REST - 3.2

#### M2
- [~~DATAREST-1348~~](https://jira.spring.io/browse/DATAREST-1348) - Upgrade to Spring Plugin 2.0.
- [~~DATAREST-1341~~](https://jira.spring.io/browse/DATAREST-1341) - Upgrade to Spring HATEOAS 1.0.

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
- [~~DATAJDBC-309~~](https://jira.spring.io/browse/DATAJDBC-309) - Support for SQL generation.
- [~~DATAJDBC-335~~](https://jira.spring.io/browse/DATAJDBC-335) - Support for `INSERT`, `UPDATE` and `DELETE` in `StatementBuilder` API.
- [~~DATAJDBC-331~~](https://jira.spring.io/browse/DATAJDBC-331) - Introduce `@MappedCollection`.
- [~~DATAJDBC-239~~](https://jira.spring.io/browse/DATAJDBC-239) - Support for multiple `JdbcTemplate`s in `@EnableJdbcRepositories`.

#### M3
- [~~DATAJDBC-327~~](https://jira.spring.io/browse/DATAJDBC-327) - Support for storing `byte[]` as BINARY.

#### RC1
- [~~DATAJDBC-374~~](https://jira.spring.io/browse/DATAJDBC-374) - Configuration options for loading embeddables.

### Spring Data Envers - 2.2

#### M1
- [~~#146~~](spring-projects/spring-data-envers/issues/146) - Avoid failure for empty results of `findRevisions`.
