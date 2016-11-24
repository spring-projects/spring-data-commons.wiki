This page contains a list of the most significant features and bugfixes implemented in the Spring Data Gosling release train that will *not* be back-ported into [Fowler](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-Fowler) service releases.

* M1 - June 1st, 2015
* RC1 - August 8th, 2015
* GA - September 1st, 2015
* SR1 - November 15th, 2015
* SR2 - December 18th, 2015
* SR4 - February 15th, 2016
* SR5 - September 20th, 2016
* SR6 - September 29th, 2016 (final SR)

### Core themes

- Upgrade Spring Framework baseline to 4.1.
- Ease implementability of custom repository code (per repo).
- Assert compatibility with Hibernate 5.
- SpEl support for `@Query` methods for MongoDB.
- Support to create Querydsl `Predicates` from web requests.

### Participating modules
1. [Spring Data Build 1.7](#spring-data-build---17)
2. [Spring Data Commons 1.11](#spring-data-commons---111)
3. [Spring Data JPA 1.9](#spring-data-jpa---19)
4. [Spring Data MongoDB 1.8](#spring-data-mongodb---18)
5. [Spring Data Neo4j 3.4](#spring-data-neo4j---34)
6. [Spring Data Solr 1.5](#spring-data-solr---15)
7. [Spring Data Elasticsearch 1.3](#spring-data-elasticsearch---13)
8. [Spring Data Couchbase 1.4](#spring-data-couchbase---14)
9. [Spring Data Cassandra 1.3](#spring-data-cassandra---13)
10. [Spring Data Gemfire 1.7](#spring-data-gemfire---17)
11. [Spring Data Redis 1.6](#spring-data-redis---16)
12. [Spring Data REST 2.4](#spring-data-rest---24)
13. [Spring Data KeyValue 1.0](#spring-data-keyvalue---10)

### Spring Data Build - 1.7

#### M1

- [~~#159~~](https://github.com/spring-projects/spring-data-build/issues/159) - Upgrade to Spring 4.1.6.

#### RC1
- [~~#183~~](https://github.com/spring-projects/spring-data-build/issues/183) - Upgrade to Spring 4.1.7.
- [~~#191~~](https://github.com/spring-projects/spring-data-build/issues/191) - Dependency upgrades: Guava 18, Jackson 1.6.

### Spring Data Commons - 1.11

#### M1

- [~~DATACMNS-542~~](https://jira.spring.io/browse/DATACMNS-542) - Simplify the process of adding custom methods to all repositories.
- [~~DATAJPA-701~~](https://jira.spring.io/browse/DATAJPA-701) - `PagedResourcesAssembler` now exposes `first` and `last` links.
- [~~DATACMNS-515~~](https://jira.spring.io/browse/DATACMNS-515) - `self`-links created by `PagedResourcesAssembler` are now canonical (i.e. not templated).
- [~~DATACMNS-684~~](https://jira.spring.io/browse/DATACMNS-684) - `ProxyProjectionFactory` allows access to the proxy target for created proxies.

#### RC1

- [~~DATACMNS-718~~](https://jira.spring.io/browse/DATACMNS-718), [~~DATACMNS-717~~](https://jira.spring.io/browse/DATACMNS-717), [~~DATACMNS-718~~](https://jira.spring.io/browse/DATACMNS-718) - Improved compatibility with Spring Boot dev-tools
- [~~DATACMNS-703~~](https://jira.spring.io/browse/DATACMNS-703) - Invalid property references now report potentially intended matches on Spring 4.2.
- [~~DATACMNS-669~~](https://jira.spring.io/browse/DATACMNS-669) - Added support to bind Querydsl Predicates to Spring MVC controllers.


### Spring Data JPA - 1.9

#### M1

- [~~DATAJPA-674~~](https://jira.spring.io/browse/DATAJPA-674), [~~DATAJPA-710~~](https://jira.spring.io/browse/DATAJPA-710) - Simplify the process of adding custom methods to all repositories.
- [~~DATAJPA-696~~](https://jira.spring.io/browse/DATAJPA-696) - Support for ad-hoc fetch graph declarations.
- [~~DATAJPA-698~~](https://jira.spring.io/browse/DATAJPA-698) - Upgrade to EclipseLink 2.6.0.
- [~~DATAJPA-703~~](https://jira.spring.io/browse/DATAJPA-703) - Assert Hibernate 5 compatibilities.

#### RC1

- [~~DATAJPA-736~~](https://jira.spring.io/browse/DATAJPA-736) - Support for non-ASCII characters in entity names.
- [~~DATAJPA-669~~](https://jira.spring.io/browse/DATAJPA-669) - Introduced `JpaContext` to expose JPA setup to the application.
- [~~DATAJPA-763~~](https://jira.spring.io/browse/DATAJPA-763) - Improved joins if fetch clauses are involved.

### Spring Data MongoDB - 1.8

#### M1

- [~~DATAMONGO-1211~~](https://jira.spring.io/browse/DATAMONGO-1211) - Simplify the process of adding custom methods to all repositories.
- [~~DATAMONGO-1244~~](https://jira.spring.io/browse/DATAMONGO-1244) - SpEl support for `@Query` methods for MongoDB.

#### RC1

- [~~DATAMONGO-1166~~](https://jira.spring.io/browse/DATAMONGO-1166) - Support for `ReadPreference` in aggregations.

### Spring Data Neo4j - 3.4

#### M1

- [~~DATAGRAPH-617~~](https://jira.spring.io/browse/DATAGRAPH-617) - Simplify the process of adding custom methods to all repositories.

### Spring Data Solr - 1.5

#### M1

- [~~DATASOLR-238~~](https://jira.spring.io/browse/DATASOLR-238) - Simplify the process of adding custom methods to all repositories.

### RC1

- [~~DATASOLR-202~~](https://jira.spring.io/browse/DATASOLR-202) - Auto pre/suffix keys in `Maps` with wildcard using - (kudos [@franciscospaeth](https://github.com/franciscospaeth)).
- [~~DATASOLR-86~~](https://jira.spring.io/browse/DATASOLR-86) - Support for range facets - (kudos [@franciscospaeth](https://github.com/franciscospaeth)).

### Spring Data Elasticsearch - 1.3

#### M1

- [~~DATAES-162~~](https://jira.spring.io/browse/DATAES-162) - Simplify the process of adding custom methods to all repositories.
- [~~DATAES-157~~](https://jira.spring.io/browse/DATAES-157) - Support for `deleteBy…` in repositories.
- [~~DATAES-159~~](https://jira.spring.io/browse/DATAES-159) - Support for bulk updates in `ElasticsearchTemplate`.

### Spring Data Couchbase - 1.4

#### M1

- [~~DATACOUCH-126~~](https://jira.spring.io/browse/DATACOUCH-126) - Simplify the process of adding custom methods to all repositories.

### Spring Data Cassandra - 1.3

### Spring Data GemFire - 1.7

#### M1

- [~~SGF-400~~](https://jira.spring.io/browse/SGF-400) - SpringContextBootstrappingInitializer Configurable ClassLoader support.
- [~~SGF-396~~](https://jira.spring.io/browse/SGF-396) - PropertyPlaceholder support for Locator/Servers in `<gfe:pool>`.
- [~~SGF-395~~](https://jira.spring.io/browse/SGF-395) - JavaConfig support with SpringContextBootstrappingInitializer.
- [~~SGF-353~~](https://jira.spring.io/browse/SGF-353) - Upgrade to Pivotal GemFire 8.1.0 GA.
- [~~SGF-196~~](https://jira.spring.io/browse/SGF-196) - Support to mutate existing Region using `<gfe:lookup-region>`.

#### RC1

- [~~SGF-414~~](https://jira.spring.io/browse/SGF-414) - Fixes client/server SSL issue when using GemFire cluster-* config properties.
- [~~SGF-409~~](https://jira.spring.io/browse/SGF-409) - SDG DataSource support for non-Spring configured GemFire Servers.
- [~~SGF-404~~](https://jira.spring.io/browse/SGF-404) - Annotation support for Expiration policy configuration.
- [~~SGF-398~~](https://jira.spring.io/browse/SGF-398) - Early Access support for `Apache Geode`.
- [~~SGF-370~~](https://jira.spring.io/browse/SGF-370) - Multi-Index definition and creation support.

#### GA

- [~~SGF-425~~](https://jira.spring.io/browse/SGF-425) - Enables LazyWiringDeclarableSupport to be re-initialized, which is useful for extending GemFire Functions during hot deployment that also need to be autowired.
- [~~SGF-423~~](https://jira.spring.io/browse/SGF-423) - Fixes SDG's Function Annotation support on execution of pure GemFire-defined Functions with proper Exception handling.
- [~~SGF-408~~](https://jira.spring.io/browse/SGF-370) - Import/export Cache/Region data snapshots.
- [~~SGF-392~~](https://jira.spring.io/browse/SGF-392) - OQL Query specific extensions (.e.g. Query Tracing) applied to Repository Query methods via Annotations.


### Spring Data Redis - 1.6

#### M1

- [~~DATAREDIS-396~~](https://jira.spring.io/browse/DATAREDIS-396), [~~DATAREDIS-388~~](https://jira.spring.io/browse/DATAREDIS-388) - Update to Jedis driver 2.7.2.
- [~~DATAREDIS-378~~](https://jira.spring.io/browse/DATAREDIS-378) - Support for ZRANGEBYLEX.

#### RC1

- [~~DATAREDIS-348~~](https://jira.spring.io/browse/DATAREDIS-315) - Switch to mp911de/lettuce.
- [~~DATAREDIS-414~~](https://jira.spring.io/browse/DATAREDIS-414) - Improve resource usage of `RedisCache`.

### Spring Data REST - 2.4

#### M1

- [~~DATAREST-293~~](https://jira.spring.io/browse/DATAREST-293) - Spring Data REST module containing the HAL browser.
- [~~DATAREST-521~~](https://jira.spring.io/browse/DATAREST-521) - Projections contain links to managed entities backing the projection.
- [~~DATAREST-507~~](https://jira.spring.io/browse/DATAREST-507) - `RepositoryEntityLinks` exposes API to create links pointing to search resources.
- [~~DATAREST-553~~](https://jira.spring.io/browse/DATAREST-553) - Remove deprecated `RepositoryRestConfiguration.setBaseUri(…)`.

#### RC1

- [~~DATAREST-621~~](https://jira.spring.io/browse/DATAREST-621) - Introduced `RepositoryRestConfigurer` for less invasive customization of Spring Data REST.
- [~~DATAREST-577~~](https://jira.spring.io/browse/DATAREST-577) - Excerpt projections are now configured automatically.
- [~~DATAREST-654~~](https://jira.spring.io/browse/DATAREST-654) - Support for translation of enum values and HAL link titles (through Spring HATEOAS).
- Improved reference documentation on projections and the HAL browser.

#### GA
- [~~DATAREST-627~~](https://jira.spring.io/browse/DATAREST-627) - JSON Editor based POST forms based on resource metadata in HAL Browser.

### Spring Data KeyValue - 1.0

#### M1

- [~~DATAKV-85~~](https://jira.spring.io/browse/DATAKV-85) - Add support for `Map` based repositories.