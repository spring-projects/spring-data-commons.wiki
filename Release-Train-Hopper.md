This page contains a list of the most significant features and bugfixes implemented in the Spring Data [Hopper](https://en.wikipedia.org/wiki/Grace_Hopper) release train that will *not* be back-ported into [Gosling](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-Gosling) service releases.

* M1 - February 12th, 2016
* RC1 - March 17th, 2016
* GA - April 6th, 2016
* SR1 - April 6th, 2016
* SR2 - June 15th, 2016
* SR3 - September 20th, 2016
* SR4 - September 29th, 2016
* SR5 - November 3rd, 2016
* SR6 - December 21st, 2016
* SR7 - Januar 26th, 2017
* SR8 - March 2nd, 2017
* SR9 - April 19th, 2017
* SR10 - April 19th, 2017
* SR11 - June 7th, 2017
* SR12 - tba

### Core themes

- Upgrade Spring Framework baseline to 4.2.
- Upgrade to Spring Data Neo4j 4.1.
- Upgrade to Spring Data Couchbase 2.1.
- Upgrade to Solr 5 (breaking change).
- Upgrade to Elasticsearch 2.2.
- Support for projections in repository query methods.
- Support for Query by Example (JPA & MongoDB).
- Object mapping and repositories for Redis.
- Include Spring Data Envers into the release train.

### Participating modules
1. [Spring Data Build 1.8](#spring-data-build---18)
2. [Spring Data Commons 1.12](#spring-data-commons---112)
3. [Spring Data JPA 1.10](#spring-data-jpa---110)
4. [Spring Data MongoDB 1.9](#spring-data-mongodb---19)
5. [Spring Data Neo4j 4.1](#spring-data-neo4j---41)
6. [Spring Data Solr 2.0](#spring-data-solr---20)
7. [Spring Data Elasticsearch 2.0](#spring-data-elasticsearch---20)
8. [Spring Data Couchbase 2.1](#spring-data-couchbase---21)
9. [Spring Data Cassandra 1.4](#spring-data-cassandra---14)
10. [Spring Data Gemfire 1.8](#spring-data-gemfire---18)
11. [Spring Data Redis 1.7](#spring-data-redis---17)
12. [Spring Data REST 2.5](#spring-data-rest---25)
13. [Spring Data KeyValue 1.1](#spring-data-keyvalue---11)
14. [Spring Data Envers 1.0](#spring-data-envers---10)

### Spring Data Build - 1.8

#### RC1
- [~~#230~~](https://github.com/spring-projects/spring-data-build/issues/230) - Upgrade Spring Framework baseline to 4.2.

### Spring Data Commons - 1.12

#### M1
- [~~DATACMNS-670~~](https://jira.spring.io/browse/DATACMNS-670) - Upgrade to Querydsl 4.
- [~~DATACMNS-89~~](https://jira.spring.io/browse/DATACMNS-89) - Support for projections in repository query methods.
- [~~DATACMNS-802~~](https://jira.spring.io/browse/DATACMNS-802) - Allow customizing the `PagedResource` instance created in `PagedResourcesAssembler`.
- [~~DATACMNS-795~~](https://jira.spring.io/browse/DATACMNS-795) - Support for Scala `Option` in repositories.
- [~~DATACMNS-787~~](https://jira.spring.io/browse/DATACMNS-787) - 	
Allow aliasing of Querydsl web bindings.
- [~~DATACMNS-785~~](https://jira.spring.io/browse/DATACMNS-785) - Add `RevisionRepository.findRevision(ID, N)` from Spring Data Envers.
- [~~DATACMNS-768~~](https://jira.spring.io/browse/DATACMNS-768) - Support JDK 8 and Guava `Optional` on repository query parameters.
- [~~DATACMNS-773~~](https://jira.spring.io/browse/DATACMNS-773) - Converter support for JSR-310's `ZoneId`.

#### RC1

- [~~DATACMNS-810~~](https://jira.spring.io/browse/DATACMNS-810) - Support for Query by Example.
- [~~DATACMNS-825~~](https://jira.spring.io/browse/DATACMNS-825) - Improved support for composed annotations.

### Spring Data JPA - 1.10

#### M1
- [~~DATAJPA-804~~](https://jira.spring.io/browse/DATAJPA-804) - Support for projections in repository query methods.
- [~~DATAJPA-821~~](https://jira.spring.io/browse/DATAJPA-821) - Upgrade to OpenJPA 2.4.
- [~~DATAJPA-765~~](https://jira.spring.io/browse/DATAJPA-765) - Upgrade to Querydsl 4.
- [~~DATAJPA-808~~](https://jira.spring.io/browse/DATAJPA-808) - JPA 2.1 `AttributeConverter` implementation for `ZoneId`.

#### RC1
- [~~DATAJPA-218~~](https://jira.spring.io/browse/DATAJPA-218) - Support for Query by Example.
- [~~DATAJPA-871~~](https://jira.spring.io/browse/DATAJPA-871) - Improved support for composed annotations.
- [~~DATAJPA-867~~](https://jira.spring.io/browse/DATAJPA-867) - Upgrades to latest persistence providers (OpenJPA 2.4.1, Hibernate 4.2.21)

### Spring Data MongoDB - 1.9

#### M1
- [~~DATAMONGO-1345~~](https://jira.spring.io/browse/DATAMONGO-1345) - Support for projections in repository query methods.
- [~~DATAMONGO-1372~~](https://jira.spring.io/browse/DATAMONGO-1372) - Out-of-the-box support for `java.util.Currency` in object mapping.
- [~~DATAMONGO-1163~~](https://jira.spring.io/browse/DATAMONGO-1163) - Allow @Indexed to be used as meta-annotation.
- [~~DATAMONGO-934~~](https://jira.spring.io/browse/DATAMONGO-934) - Add support for the bulk operations introduced in MongoDB 2.6.
- [~~DATAMONGO-1238~~](https://jira.spring.io/browse/DATAMONGO-1238) - Upgrade to Querydsl 4.
- [~~DATAMONGO-1291~~](https://jira.spring.io/browse/DATAMONGO-1291) - 	
Allow @Document to be used as meta-annotation.

#### RC1
- [~~DATAMONGO-1245~~](https://jira.spring.io/browse/DATAMONGO-1245) - Support for Query by Example.
- [~~DATAMONGO-1373~~](https://jira.spring.io/browse/DATAMONGO-1373) - Improved support for composed annotations.
- [~~DATAMONGO-1326~~](https://jira.spring.io/browse/DATAMONGO-1326) - Support for `$lookup` in aggregations.


### Spring Data Neo4j - 4.1

#### M1
- Re-integrate Spring Data Neo4j 4.x into the release train.
- DATAGRAPH-824 - Upgrade to Neo4j OGM 2.0 M2.
  - Infrastructure for multiple transport implementations, currently HTTP, Bolt and embedded.
  - Performance improvements through more reflection caching.
  - Performance improvements through transactional batching of bulk updates.
  - Performance improvements through new query generation approach, caching generated queries.

- [~~DATAGRAPH-787~~](https://jira.spring.io/browse/DATAGRAPH-787) - Derived finders use an incorrect return type and target entity when the finder is defined in a hierarchy.
- [~~DATAGRAPH-765~~](https://jira.spring.io/browse/DATAGRAPH-765) - Full support of rich relationship entities
- [~~DATAGRAPH-700~~](https://jira.spring.io/browse/DATAGRAPH-700) - Support mapping of domain entities, maps and collections in @QueryResults.
- [~~DATAGRAPH-810~~](https://jira.spring.io/browse/DATAGRAPH-810) - Upgrade Neo4j to 2.3.2.

#### RC1
- [~~DATAGRAPH-835~~](https://jira.spring.io/browse/DATAGRAPH-835) - Upgrade to Neo4j OGM 2.0 M3.


### Spring Data Solr - 2.0

#### M1
- [~~DATASOLR-232~~](https://jira.spring.io/browse/DATASOLR-232), [~~DATASOLR-228~~](https://jira.spring.io/browse/DATASOLR-228) - Upgrade to Solr 5.

#### RC1
- [~~DATASOLR-280~~](https://jira.spring.io/browse/DATASOLR-280) - Maintain sort order of facet fields.

### Spring Data Elasticsearch - 2.0

#### M1 (1.4)
- [~~DATAES-216~~](https://jira.spring.io/browse/DATAES-216) - Support for indices boost.
- [~~DATAES-209~~](https://jira.spring.io/browse/DATAES-209) - Handle dynamic mapping annotation at field level

#### RC1
- [~~DATAES-237~~](https://jira.spring.io/browse/DATAES-237) - Upgrade to Elasticsearch 2.0.
- [~~DATAES-211~~](https://jira.spring.io/browse/DATAES-211) - Path-configuration fails to load configs from inside jars.
- [~~DATAES-236~~](https://jira.spring.io/browse/DATAES-236) - Clear the search contexts associated with specified scroll id.
- [~~DATAES-188~~](https://jira.spring.io/browse/DATAES-188) - Source filtering feature implementation.
- [~~DATAES-241~~](https://jira.spring.io/browse/DATAES-241) - Remove dependency to commons-collections.

### Spring Data Couchbase - 2.1

#### M1
- Re-integrate Spring Data Couchbase 2.x into the release train.

#### RC1
- [~~DATACOUCH-215~~](https://jira.spring.io/browse/DATACOUCH-215) - Separate configuration for core SDK components and repositories.

### Spring Data Cassandra - 1.4


### Spring Data Gemfire - 1.8

#### M1

- [~~SGF-373~~](https://jira.spring.io/browse/SGF-373) - Included support for GemFire in Spring Session.
- [~~SGF-387~~](https://jira.spring.io/browse/SGF-387) - Support for GemFire 8.2.0 GA.
- [~~SGF-429~~](https://jira.spring.io/browse/SGF-429) - SDG Repository support cleanup.
- [~~SGF-432~~](https://jira.spring.io/browse/SGF-432) - Fixes for proper Index (error) handling.
- [~~SGF-439~~](https://jira.spring.io/browse/SGF-439) - + related JIRAs; Additional support for Durable Clients.

#### RC1
- [~~SGF-469~~](https://jira.spring.io/browse/SGF-469) - CDI support for Spring Data Gemfire.


### Spring Data Redis - 1.7

#### M1
- [~~DATAREDIS-315~~](https://jira.spring.io/browse/DATAREDIS-315) - Support for Redis Cluster.
- [~~DATAREDIS-437~~](https://jira.spring.io/browse/DATAREDIS-437) - Upgrade to Jedis 2.8.
- [~~DATAREDIS-405~~](https://jira.spring.io/browse/DATAREDIS-405) - Deprecate jredis and srp.
- [~~DATAREDIS-458~~](https://jira.spring.io/browse/DATAREDIS-458) - Upgrade to lettuce 3.4.1.

#### RC1
- [~~DATAREDIS-425~~](https://jira.spring.io/browse/DATAREDIS-425) - Support for object mapping and repositories.
- [~~DATAREDIS-479~~](https://jira.spring.io/browse/DATAREDIS-479) - Upgrade to Jedis 2.8.1.
- [~~DATAREDIS-476~~](https://jira.spring.io/browse/DATAREDIS-476) - SSL support for LettuceConnectionFactory.
- [~~DATAREDIS-478~~](https://jira.spring.io/browse/DATAREDIS-478) - Upgrade to lettuce 3.4.2.

### Spring Data REST - 2.5

#### M1
- [~~DATAREST-724~~](https://jira.spring.io/browse/DATAREST-724) - Add SPI to allow customizing which property should uniquely identify an item resource.
- [~~DATAREST-473~~](https://jira.spring.io/browse/DATAREST-473) - Add option to disable default exposure of public repository interfaces.
- [~~DATAREST-708~~](https://jira.spring.io/browse/DATAREST-708) - Upgrade to Querydsl 4.

#### RC1
- [~~DATAREST-775~~](https://jira.spring.io/browse/DATAREST-775) - Support for nested associations.
- [~~DATAREST-776~~](https://jira.spring.io/browse/DATAREST-776) - Support for lookup types.

### Spring Data KeyValue - 1.1

#### M1
- [~~DATAKV-119~~](https://jira.spring.io/browse/DATAKV-119) - Upgrade to Querydsl 4.


### Spring Data Envers - 1.0

#### M1
- Integrate project into release train.