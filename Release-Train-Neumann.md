This page contains a list of the most significant features and bugfixes implemented in the Spring Data [Neumann](https://en.wikipedia.org/wiki/Klara_Dan_von_Neumann) release train that will *not* be back-ported into [Moore](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-Moore) service releases.

* M1 - Jan 16, 2020
* M2 - Jan 17, 2020
* M3 - Feb 12, 2020
* M4 - March 11, 2020
* RC1 - April 2, 2020
* RC2 - April 28, 2020
* GA - May 12, 2020
* OSS Support until: May 2021
* End of Life: February 2022

### Core themes

- Include Spring Data R2DBC into the release train.
- Repository support for Kotlin Coroutines.
- Upgrade to MongoDB Driver 4.
- Upgrade to Cassandra Driver 4.
- Upgrade to Couchbase SDK 3
- Upgrade to Querydsl 4.3
- Upgrade to Elasticsearch 7 and fully revise Template API for consistent Elasticsearch usage
- Merge of Spring Data for Apache Geode and Spring Data GemFire into a single Spring Data Geode module.
- Joda-Time and ThreeTenBackport support deprecated.

### Participating modules
1. [Spring Data Build 2.3](#spring-data-build---23)
2. [Spring Data Commons 2.3](#spring-data-commons---23)
3. [Spring Data JPA 2.3](#spring-data-jpa---23)
4. [Spring Data MongoDB 3.0](#spring-data-mongodb---30)
5. [Spring Data Neo4j 5.3](#spring-data-neo4j---53)
6. [Spring Data for Apache Solr 4.1](#spring-data-for-apache-solr---41)
7. [Spring Data Elasticsearch 4.0](#spring-data-elasticsearch---40)
8. [Spring Data Couchbase 4.0](#spring-data-couchbase---40)
9. [Spring Data for Apache Cassandra 3.0](#spring-data-for-apache-cassandra---30)
10. [Spring Data for Apache Geode 2.3](#spring-data-for-apache-geode---23)
11. [Spring Data Redis 2.3](#spring-data-redis---23)
12. [Spring Data REST 3.3](#spring-data-rest---33)
13. [Spring Data KeyValue 2.3](#spring-data-keyvalue---23)
14. [Spring Data LDAP 2.3](#spring-data-ldap---23)
15. [Spring Data JDBC 2.0](#spring-data-jdbc---20)
16. [Spring Data R2DBC 1.1](#spring-data-r2dbc---11)
17. [Spring Data Envers 2.3](#spring-data-envers---23)

### Spring Data Build - 2.3

#### M1

### Spring Data Commons - 2.3

#### M1

- [~~DATACMNS-1508~~](https://jira.spring.io/browse/DATACMNS-1508) - Repository support for Kotlin Coroutines.
- [~~DATACMNS-1591~~](https://jira.spring.io/browse/DATACMNS-1591) - `@Primary` is now considered on repository interfaces.
- [~~DATACMNS-1596~~](https://jira.spring.io/browse/DATACMNS-1596) - Modules not exposing identifying annotations do not claim repository interfaces anymore.
- [~~DATACMNS-1639~~](https://jira.spring.io/browse/DATACMNS-1639) - Support for fully immutable types (setting properties via copy constructors).
- [~~DATACMNS-1645~~](https://jira.spring.io/browse/DATACMNS-1645) - Add `search` prefix for part tree queries.

#### M3

- [~~DATACMNS-1615~~](https://jira.spring.io/browse/DATACMNS-1615) - Allow fine grained store specific converter registration.
- [~~DATACMNS-1666~~](https://jira.spring.io/browse/DATACMNS-1666) - Deprecate Joda-Time and ThreeTenBackport support.
- [~~DATACMNS-1610~~](https://jira.spring.io/browse/DATACMNS-1610) - Unified APIs for `PersistentPropertyPath` access on objects.

### Spring Data JPA - 2.3

#### M1

### Spring Data MongoDB - 3.0

#### M1

- [DATAMONGO-2331](https://jira.spring.io/browse/DATAMONGO-2331) - Support for update with an aggregation pipeline.

#### M2

- [DATAMONGO-2427](https://jira.spring.io/browse/DATAMONGO-2427) - Upgrade to MongoDB Driver 4.0.

#### RC1

- [~~DATAMONGO-2477~~](https://jira.spring.io/browse/DATAMONGO-2477) - Disable auto-index creation by default.
- [~~DATAMONGO-2501~~](https://jira.spring.io/browse/DATAMONGO-2501) - Upgrade to Querydsl 4.3.

### Spring Data Neo4j - 5.3

#### M1

### Spring Data for Apache Solr - 4.1

- [DATASOLR-558](https://jira.spring.io/browse/DATASOLR-558) - Upgrade to Apache Solr 8.4.

#### M1

### Spring Data Elasticsearch - 4.0

#### M1

- [~~DATAES-488~~](https://jira.spring.io/browse/DATAES-488) - Add reactive client support.
- [~~DATAES-629~~](https://jira.spring.io/browse/DATAES-629) - Move `ElasticsearchEntityMapper` to convert package and rename to `MappingElasticsearchConverter`.
- [~~DATAES-631~~](https://jira.spring.io/browse/DATAES-631) - Consolidate query objects.
- [~~DATAES-632~~](https://jira.spring.io/browse/DATAES-632) - Use single Query type in Template API methods.
- [~~DATAES-634~~](https://jira.spring.io/browse/DATAES-634) - Rearrange methods in Template API.
- [~~DATAES-672~~](https://jira.spring.io/browse/DATAES-672) - Introduce `SearchHit` to enrich an Entity type.
- [~~DATAES-673~~](https://jira.spring.io/browse/DATAES-673) - Create a Ssl Rest Client using `SslContext` and `HostnameVerifier`.
- [~~DATAES-677~~](https://jira.spring.io/browse/DATAES-677) - Upgrade to Elasticsearch 7.4.
- [~~DATAES-713~~](https://jira.spring.io/browse/DATAES-713) - Transfer returned aggregations from the `AggregatedPage` to the `SearchHits`.
- [~~DATAES-714~~](https://jira.spring.io/browse/DATAES-714) - Sort results should be returned in the `SearchHits`.
- [~~DATAES-715~~](https://jira.spring.io/browse/DATAES-715) - Highlight results should be returned in the `SearchHits`.
- [~~DATAES-717~~](https://jira.spring.io/browse/DATAES-717) - Enable Repositories to return a `SearchHits` instance instead of a list.
- [~~DATAES-718~~](https://jira.spring.io/browse/DATAES-718) - Deprecate `@Score` and `scoreProperty`.
- [~~DATAES-723~~](https://jira.spring.io/browse/DATAES-723) - Cleanup `ElasticsearchRepository` interface.

#### RC1

- [~~DATAES-68~~](https://jira.spring.io/browse/DATAES-68) - Add support for auditing annotations.
- [~~DATAES-382~~](https://jira.spring.io/browse/DATAES-382) - Add Exception translation for Elasticsearch errors.
- [~~DATAES-766~~](https://jira.spring.io/browse/DATAES-766) - Replace `CloseableIterator` with `SearchHitsIterator` in stream operations.
- [~~DATAES-771~~](https://jira.spring.io/browse/DATAES-771) - Add after-save entity callbacks support.

### Spring Data Couchbase - 4.0

#### M4

- [~~DATACOUCH-504~~](https://jira.spring.io/browse/DATACOUCH-504) - Upgrade to Couchbase SDK 4.0.

### Spring Data for Apache Cassandra - 3.0

#### M1

- [~~DATACASS-656~~](https://jira.spring.io/browse/DATACASS-656) - Upgrade to Cassandra Driver 4.3.

#### M3

- [~~DATACASS-708~~](https://jira.spring.io/browse/DATACASS-708) - Extend `QueryOptions` with serial consistency and execution profile
- [~~DATACASS-728~~](https://jira.spring.io/browse/DATACASS-728) - Deprecate Joda-Time and ThreeTenBackport support.

#### RC1

- [~~DATACASS-84~~](https://jira.spring.io/browse/DATACASS-84) - Provide support for naming strategies.
- [~~DATACASS-470~~](https://jira.spring.io/browse/DATACASS-470) - Move Cassandra type resolution into `MappingCassandraConverter`.
- [~~DATACASS-741~~](https://jira.spring.io/browse/DATACASS-741) - Add support for `@Value`.

#### RC2

- [~~DATACASS-167~~](https://jira.spring.io/browse/DATACASS-167) - Support for embeddable types.
- [~~DATACASS-465~~](https://jira.spring.io/browse/DATACASS-465) - Add mapping for frozen collections.

### Spring Data for Apache Geode - 2.3

#### M1

### Spring Data Redis - 2.3

#### M3

- [~~DATAREDIS-611~~](https://jira.spring.io/browse/DATAREDIS-611) - Improve Template API by using Java 8 types.

### Spring Data REST - 3.3

#### M1

### Spring Data LDAP - 2.3

#### RC1

- [~~DATALDAP-149~~](https://jira.spring.io/browse/DATALDAP-149) - Upgrade to Querydsl 4.3.

### Spring Data JDBC - 2.0

#### M1

- [~~DATAJDBC-219~~](https://jira.spring.io/browse/DATAJDBC-219) - Support for optimistic locking.
- [~~DATAJDBC-234~~](https://jira.spring.io/browse/DATAJDBC-234) - Support properties file based query declaration.

#### M3

- [~~DATAJDBC-101~~](https://jira.spring.io/browse/DATAJDBC-101) - Support for `PagingAndSortingRepository`.
- [~~DATAJDBC-464~~](https://jira.spring.io/browse/DATAJDBC-464) - Apply conversions to parameters of methods.

#### RC1

- [~~DATAJDBC-454~~](https://jira.spring.io/browse/DATAJDBC-454) - Remove ids from events where full entities are present.
- [~~DATAJDBC-455~~](https://jira.spring.io/browse/DATAJDBC-455) - Database Dialect discovery.
- [~~DATAJDBC-487~~](https://jira.spring.io/browse/DATAJDBC-487) - Default IdentifierProcessing should respect JDBC driver's setting.
- [~~DATAJDBC-512~~](https://jira.spring.io/browse/DATAJDBC-512) - Add default dialect for H2 Database.
- [~~DATAJDBC-513~~](https://jira.spring.io/browse/DATAJDBC-513) - Introduce Query, Criteria and Update Objects for Spring Data Relational.
- [~~DATAJDBC-514~~](https://jira.spring.io/browse/DATAJDBC-514) - Add infrastructure for query derivation in Spring Data Relational.

#### RC1

- [~~DATAJDBC-318~~](https://jira.spring.io/browse/DATAJDBC-318) - Query derivation.

### Spring Data R2DBC - 1.1

#### M3

- [~~#220~~](https://github.com/spring-projects/spring-data-r2dbc/issues/220) - Add `R2dbcEntityTemplate`.

#### M4 

- [~~#164~~](https://github.com/spring-projects/spring-data-r2dbc/issues/164) - SpEL support in `@Query`.
- [~~#189~~](https://github.com/spring-projects/spring-data-r2dbc/issues/189) - Support for `StatementFilterFunction`.
- [~~#289~~](https://github.com/spring-projects/spring-data-r2dbc/issues/289) - Support for `Criteria` composition.

#### RC1

- [~~#282~~](https://github.com/spring-projects/spring-data-r2dbc/issues/282) - Support query derivation.

### Spring Data Envers - 2.3

#### M1
