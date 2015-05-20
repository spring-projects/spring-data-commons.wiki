This page contains a list of the most significant features and bugfixes implemented in the Spring Data Gosling release train that will *not* be back-ported into [Fowler](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-Fowler) service releases.

* M1 - TBA
* RC1 - TBA
* GA - TBA

### Core themes

* Upgrade Spring Framework baseline to 4.1.
* Support for Querydsl 4.0.
* Ease implementability of custom repository code (per repo, for all repositories).
* Query augmentation (e.g. for soft-deletes in JPA).
* SpEl support for `@Query` methods for (non-JPA modules, basis for security integration).
* Dynamic projections on repository query method level (return type, fetch-graph-like).
* Advanced MongoDB 3.0 support (BSON types).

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

### Spring Data Build - 1.7

#### M1

- [#159](https://github.com/spring-projects/spring-data-build/issues/159) - Upgrade to Spring 4.1.6.

### Spring Data Commons - 1.11
### Spring Data JPA - 1.9
### Spring Data MongoDB - 1.8
### Spring Data Neo4j - 3.4
### Spring Data Solr - 1.5
### Spring Data Elasticsearch - 1.3
### Spring Data Couchbase - 1.4
### Spring Data Cassandra - 1.3
### Spring Data Gemfire - 1.7


- [SGF-400](https://jira.spring.io/browse/SGF-400) - SpringContextBootstrappingInitializer Configurable ClassLoader support.
- [SGF-396](https://jira.spring.io/browse/SGF-396) - PropertyPlaceholder support for Locator/Servers in `<gfe:pool>`.
- [SGF-395](https://jira.spring.io/browse/SGF-395) - JavaConfig support with SpringContextBootstrappingInitializer.
- [SGF-353](https://jira.spring.io/browse/SGF-353) - Upgrade to Pivotal GemFire 8.1.0 GA.
- [SGF-370](https://jira.spring.io/browse/SGF-370) - Multi-Index definition and creation support.
- [SGF-196](https://jira.spring.io/browse/SGF-196) - Support to mutate existing Region using `<gfe:lookup-region>`.

### Spring Data Redis - 1.6
### Spring Data REST - 2.4