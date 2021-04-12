This page contains a list of the most significant features and bugfixes implemented in the Spring Data [Ockham](https://en.wikipedia.org/wiki/William_of_Ockham) release train that will *not* be back-ported into [Neumann](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-Neumann) service releases. With this release train, we switch to a calver-based versioning scheme for the release train. The version follows the pattern `YYYY.minor.micro` where `minor` starts at 0 each year and gets incremented for each release in that year. 

* M1 - Jun 25, 2020
* M2 - Aug 12, 2020
* RC1 - Sept 16, 2020
* RC2 - Oct 14, 2020
* GA - Oct 28, 2020
* OSS Support until: November 2021
* End of Life: August 2022

### Core themes

- Switch Release Train version to calver (`2020.0.0`) and introduce `spring-data-bom` artifact.
- Improve Graal Native Image experience.
- Reactive SpEL context extensions and auditing support.
- Include SDN-RX as Spring Data Neo4j 6.0.
- Refactor Spring Data R2DBC on top of Spring Framework’s R2DBC module.
- Upgrade to Redis 6.0.
- De-lombok production code.

### Summarizing blog posts

- [What's new in Spring Data MongoDB 3.1?](https://spring.io/blog/2020/11/13/spring-data-2020-0-new-and-noteworthy-in-spring-data-mongodb-3-1)
- [What's new in Spring Data R2DBC 1.2?](https://spring.io/blog/2020/11/18/spring-data-2020-0-new-and-noteworthy-in-spring-data-r2dbc-1-2)
- [What's new in Spring Data Neo4j 6.0?](https://spring.io/blog/2020/11/20/spring-data-2020-0-new-and-noteworthy-in-spring-data-neo4j-6-0)
- [What's new in Spring Data Elasticsearch 4.1?](https://spring.io/blog/2020/11/24/spring-data-2020-0-new-and-noteworthy-in-spring-data-elasticsearch-4-1)
- [What's new in Spring Data for Apache Cassandra 3.1?](https://spring.io/blog/2020/11/26/spring-data-2020-0-new-and-noteworthy-in-spring-data-for-apache-cassandra-3-1)

### Participating modules
1. [Spring Data Build 2.4](#spring-data-build---24)
2. [Spring Data Commons 2.4](#spring-data-commons---24)
3. [Spring Data JPA 2.4](#spring-data-jpa---24)
4. [Spring Data MongoDB 3.1](#spring-data-mongodb---31)
5. [Spring Data Neo4j 6.0](#spring-data-neo4j---60)
6. [Spring Data for Apache Solr 4.2](#spring-data-for-apache-solr---42)
7. [Spring Data Elasticsearch 4.1](#spring-data-elasticsearch---41)
8. [Spring Data Couchbase 4.1](#spring-data-couchbase---4.1)
9. [Spring Data for Apache Cassandra 3.1](#spring-data-for-apache-cassandra---31)
10. [Spring Data for Apache Geode 2.4](#spring-data-for-apache-geode---24)
11. [Spring Data Redis 2.4](#spring-data-redis---24)
12. [Spring Data REST 3.4](#spring-data-rest---34)
13. [Spring Data KeyValue 2.4](#spring-data-keyvalue---24)
14. [Spring Data LDAP 2.4](#spring-data-ldap---24)
15. [Spring Data JDBC 2.1](#spring-data-jdbc---21)
16. [Spring Data R2DBC 1.2](#spring-data-r2dbc---12)
17. [Spring Data Envers 2.4](#spring-data-envers---24)

### Spring Data Build - 2.4

#### M1

- [~~#1100~~](https://github.com/spring-projects/spring-data-build/issues/1100) - Remove BOM in favor of Spring Data BOM.

### Spring Data Commons - 2.4

#### M1

- [~~DATACMNS-1653~~](https://jira.spring.io/browse/DATACMNS-1653) - Add support for RxJava 3.

#### M2

- [~~DATACMNS-1108~~](https://jira.spring.io/browse/DATACMNS-1108) - Reactive support for SpEL expressions using Reactor's Context abstraction.
- [~~DATACMNS-1231~~](https://jira.spring.io/browse/DATACMNS-1231) - Add infrastructure for reactive auditing.
- [~~DATACMNS-1754~~](https://jira.spring.io/browse/DATACMNS-1754) - Support nested classes/interfaces for repository fragments.
- [~~DATACMNS-1764~~](https://jira.spring.io/browse/DATACMNS-1764) - Allow registration of QueryMethod invocation listeners for metrics collection.

#### RC2

- [~~DATACMNS-1637~~](https://jira.spring.io/browse/DATACMNS-1637) - Add default `stream()` method to `CloseableIterator`.
- [~~DATACMNS-1762~~](https://jira.spring.io/browse/DATACMNS-1762) - Allow `Optional` fields in projection. 

### Spring Data JPA - 2.4

#### M1

### Spring Data MongoDB - 3.1 

- [New & Noteworthy blog post](https://spring.io/blog/2020/11/13/spring-data-2020-0-new-and-noteworthy-in-spring-data-mongodb-3-1)

#### M1

- [~~DATAMONGO-2556~~](https://jira.spring.io/browse/DATAMONGO-2556) - Support `countAll()` in `MongoOperations`.

#### M2

- [~~DATAMONGO-1894~~](https://jira.spring.io/browse/DATAMONGO-1894) - Use reactive subscriber context for SpEL evaluation in query execution.
- [~~DATAMONGO-2536~~](https://jira.spring.io/browse/DATAMONGO-2536) - Add option to discard results on `$out` and `$merge`.
- [~~DATAMONGO-2586~~](https://jira.spring.io/browse/DATAMONGO-2586) - Add support for reactive auditing.

#### RC2

- [~~DATAMONGO-2294~~](https://jira.spring.io/browse/DATAMONGO-2294) - Support multiple parameters for query field projections.
- [~~DATAMONGO-2596~~](https://jira.spring.io/browse/DATAMONGO-2596) - Introduce extension to render `KProperty`/`KPropertyPath` as property path.
- [~~DATAMONGO-2630~~](https://jira.spring.io/browse/DATAMONGO-2630) - Add support for suspend repository query methods returning `List<T>`.


### Spring Data Neo4j - 6.0

- [New & Noteworthy blog post](https://spring.io/blog/2020/11/20/spring-data-2020-0-new-and-noteworthy-in-spring-data-neo4j-6-0)

#### M1

### Spring Data for Apache Solr - 4.2

#### M1

### Spring Data Elasticsearch - 4.1

- [New & Noteworthy blog post](https://spring.io/blog/2020/11/24/spring-data-2020-0-new-and-noteworthy-in-spring-data-elasticsearch-4-1)

#### M1

- [~~DATAES-263~~](https://jira.spring.io/browse/DATAES-263) - Inner Hits support.
- [~~DATAES-866~~](https://jira.spring.io/browse/DATAES-866) - Implement suggest search in reactive client.
- [~~DATAES-678~~](https://jira.spring.io/browse/DATAES-678) - Introduce `ReactiveIndexOperations`.

#### M2

- [~~DATAES-321~~](https://jira.spring.io/browse/DATAES-321) - Support time base rolling indices.
- [~~DATAES-612~~](https://jira.spring.io/browse/DATAES-612) - Add support for index templates.
- [~~DATAES-886~~](https://jira.spring.io/browse/DATAES-886) - Add support for reactive auditing.

### Spring Data Couchbase - 4.1

#### M1

### Spring Data for Apache Cassandra - 3.1

- [New & noteworthy blog post](https://spring.io/blog/2020/11/26/spring-data-2020-0-new-and-noteworthy-in-spring-data-for-apache-cassandra-3-1)

#### M2

- [~~DATACASS-767~~](https://jira.spring.io/browse/DATACASS-767) - Allow configuring keyspace per `Statement`.
- [~~DATACASS-784~~](https://jira.spring.io/browse/DATACASS-784) - Add support for reactive auditing.
- [~~DATACASS-788~~](https://jira.spring.io/browse/DATACASS-788) - Use reactive subscriber context for SpEL evaluation in query execution.

#### RC2

- [~~DATACASS-806~~](https://jira.spring.io/browse/DATACASS-806) - Add support for suspend repository query methods returning `List<T>`.
- [~~DATACASS-809~~](https://jira.spring.io/browse/DATACASS-809) - Add `queryForStream` methods to `CqlOperations`.
- [~~DATACASS-810~~](https://jira.spring.io/browse/DATACASS-810) - Add `DataClassRowMapper`.

### Spring Data for Apache Geode - 2.4

#### M1

### Spring Data Redis - 2.4

#### M1

- [~~DATAREDIS-1150~~](https://jira.spring.io/browse/DATAREDIS-1150) - Add reactive variant of `RedisClusterCommands`.

#### M2

- [~~DATAREDIS-1082~~](https://jira.spring.io/browse/DATAREDIS-1082) - Expose cache metrics for `RedisCache`.

#### RC1

- [~~DATAREDIS-1046~~](https://jira.spring.io/browse/DATAREDIS-1046) - Implement Redis 6.0 ACL in Spring Data.
- [~~DATAREDIS-1196~~](https://jira.spring.io/browse/DATAREDIS-1196) - Add support for `LPOS` command.

#### RC2

- [~~DATAREDIS-729~~](https://jira.spring.io/browse/DATAREDIS-729) - Support reverseRangeByLex and lexCount commands.
- [~~DATAREDIS-1223~~](https://jira.spring.io/browse/DATAREDIS-1223) - Upgrade to Lettuce 6.0 GA.

### Spring Data REST - 3.4

#### M1

### Spring Data LDAP - 2.4

#### M1

### Spring Data JDBC - 2.1

#### M2

- [~~DATAJDBC-256~~](https://jira.spring.io/browse/DATAJDBC-256) - Add support for Oracle.
- [~~DATAJDBC-572~~](https://jira.spring.io/browse/DATAJDBC-572) - Enable specification of a repository base class.

#### RC2

- [~~DATAJDBC-430~~](https://jira.spring.io/browse/DATAJDBC-430) - Add support for using Spring beans as `RowMapper` or `ResultSetExtractor`.

### Spring Data R2DBC - 1.2

- [New & noteworthy blog post](https://spring.io/blog/2020/11/18/spring-data-2020-0-new-and-noteworthy-in-spring-data-r2dbc-1-2)

#### M2

- [~~#215~~](https://github.com/spring-projects/spring-data-r2dbc/issues/215) - Add lifecycle callbacks and EntityCallback support.
- [~~#281~~](https://github.com/spring-projects/spring-data-r2dbc/issues/281) - Add support for auditing.
- [~~#407~~](https://github.com/spring-projects/spring-data-r2dbc/issues/407) - Add ReactiveSortingRepository support.
- [~~#411~~](https://github.com/spring-projects/spring-data-r2dbc/issues/411) - Introduce `EnumWriteSupport` for simpler pass-thru of enum values.
- [~~#412~~](https://github.com/spring-projects/spring-data-r2dbc/issues/412) - Refactor Spring Data R2DBC on top of Spring R2DBC.
- [~~#414~~](https://github.com/spring-projects/spring-data-r2dbc/issues/414) - Use reactive subscriber context for SpEL evaluation in query execution.

#### RC1

- [~~#423~~](https://github.com/spring-projects/spring-data-r2dbc/issues/423) - Add r2dbc-postgresql Geotypes to simple types.
- [~~#447~~](https://github.com/spring-projects/spring-data-r2dbc/issues/447) - Register `R2dbcConverter` bean and deprecate `ReactiveDataAccessStrategy`.
- [~~#450~~](https://github.com/spring-projects/spring-data-r2dbc/issues/450) - Add support for `@Value` when creating entities using their constructor.
- [~~#453~~](https://github.com/spring-projects/spring-data-r2dbc/issues/453) - Introduce converters to consume Postgres Json and convert these to `String`/`byte[]`.

#### RC2

- [~~#395~~](https://github.com/spring-projects/spring-data-r2dbc/issues/395) - Allow `suspend` + `List` in `CoroutineCrudRepository`.

### Spring Data Envers - 2.4

#### M1
