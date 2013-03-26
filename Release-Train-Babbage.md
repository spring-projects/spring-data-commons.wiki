# Release train - Babbage

EDA - May 3rd, 2013

## Participating modules

### Spring Data Commons - 1.6
* `HandlerMethodArgumentResolver` implementations for `Pageable` and `Sort` - [~~DATACMNS-117~~](https://jira.springsource.org/browse/DATACMNS-117)
* Extended `Pageable`/`Page` API - [~~DATACMNS-286~~](https://jira.springsource.org/browse/DATACMNS-286)
* General support for ignoring case on `Order` - [~~DATACMNS-281~~](https://jira.springsource.org/browse/DATACMNS-281)
* Basic support for `count…By(…)` in derived queries - [~~DATACMNS-303~~](https://jira.springsource.org/browse/DATACMNS-303)

### Spring Data JPA - 1.4
* Support for `count…By(…)` in derived queries - [~~DATAJPA-231~~](https://jira.springsource.org/browse/DATAJPA-231)

### Spring Data MongoDB - 1.3
* Support for `count…By(…)` in derived queries - [~~DATAMONGO-636~~](https://jira.springsource.org/browse/DATAMONGO-636)
* Support for MongoDB aggregation framework - [DATAMONGO-586](https://jira.springsource.org/browse/DATAMONGO-586)

### Spring Data Neo4j - 2.3
* CDI integration - [DATAGRAPH-340](https://jira.springsource.org/browse/DATAGRAPH-340)
* Support for `@PersistenceConstructor` - [DATAGRAPH-341](https://jira.springsource.org/browse/DATAGRAPH-341)
* `AnnotationBasedPersistentProperty` (to benefit from annotation caching introduced in Spring Data Commons)
* Support for `count…By(…)` in derived queries (?)

### Spring Data Gemfire
* Support for `count…By(…)` in derived queries (?)
* CDI support (?)

### Spring Data REST - 1.1
* Support for non-JPA repositories

### Spring Data Solr - 1.0
* TBD

### Spring Data Elasticsearch - 1.0 M1
* TBD