This page contains a list of the most significant features and bugfixes implemented in the Spring Data Babbage release train that will *not* be back-ported into Arora service releases.

* M1 - May 3rd, 2013
* RC1 - Aug 5th, 2013
* GA - EDA, SpringOne 2013

# Participating modules

## Spring Data Build - 1.1
### M1 (1.1.0)
* [#10](https://github.com/SpringSource/spring-data-build/issues/10) - Upgrade to latest Querydsl (3.x).
* [#15](https://github.com/SpringSource/spring-data-build/issues/15) - Raise source compatibility to 1.6.

### RC1 (1.1.1)
* [#19](https://github.com/SpringSource/spring-data-build/issues/19) - Upgrade to Querydsl 3.2.2.

## Spring Data Commons - 1.6
### M1
* [~~DATACMNS-117~~](https://jira.springsource.org/browse/DATACMNS-117) - `HandlerMethodArgumentResolver` implementations for `Pageable` and `Sort`.
* [~~DATACMNS-286~~](https://jira.springsource.org/browse/DATACMNS-286) - Extended `Pageable`/`Page` API.
* [~~DATACMNS-281~~](https://jira.springsource.org/browse/DATACMNS-281) - General support for ignoring case on `Order`.
* [~~DATACMNS-303~~](https://jira.springsource.org/browse/DATACMNS-303) - Basic support for `count…By(…)` in derived queries.
* [~~DATACMNS-319~~](https://jira.springsource.org/browse/DATACMNS-319) - More lenient lookup of repository beans from `Repositories`.
* [~~DATACMNS-310~~](https://jira.springsource.org/browse/DATACMNS-310) - Integrate best-effort transaction manager from Neo4j module.
* [~~DATACMNS-299~~](https://jira.springsource.org/browse/DATACMNS-299), [~~DATACMNS-322~~](https://jira.springsource.org/browse/DATACMNS-322) - Improved CDI features.
* [~~DATACMNS-295~~](https://jira.springsource.org/browse/DATACMNS-295) - Ability to set `modifyOnCreation` flag on `AuditingHandler`.
* [~~DATACMNS-330~~](https://jira.springsource.org/browse/DATACMNS-330) - Simplified configuration of web integration.
* [~~DATACMNS-331~~](https://jira.springsource.org/browse/DATACMNS-331) - Introduce `PagedResourcesAssembler` to turn `Page` instances into `PagedResources`.
* [~~DATACMNS-333~~](https://jira.springsource.org/browse/DATACMNS-333) - Jackson 2 support for repository initializers.

### RC1
* [~~DATACMNS-344~~](https://jira.springsource.org/browse/DATACMNS-344) - `Repositories` now also works with non-`CrudRepository` implementations.
* [~~DATACMNS-350~~](https://jira.springsource.org/browse/DATACMNS-350) - Improve extensibility of `Parameters`/`Parameter` in repository subsystem.

### GA 
* [~~DATACMNS-355~~](https://jira.springsource.org/browse/DATACMNS-355), [~~DATACMNS-356~~](https://jira.springsource.org/browse/DATACMNS-356) - Spring 4 integration improvements (ConversionService in auditing and JDK 8 variable name resolving if present.
* [~~DATACMNS-341~~](https://jira.springsource.org/browse/DATACMNS-341) - Repository proxying now uses container provided class loader.
* [~~DATACMNS-357~~](https://jira.springsource.org/browse/DATACMNS-357) - Out of the box support for is-new state detection for primitive identifiers.

## Spring Data JPA - 1.4
### M1
* [~~DATAJPA-231~~](https://jira.springsource.org/browse/DATAJPA-231) - Support for Querydsl 3.0.
* [~~DATAJPA-231~~](https://jira.springsource.org/browse/DATAJPA-231) - Support for `count…By(…)` in derived queries.
* [~~DATAJPA-296~~](https://jira.springsource.org/browse/DATAJPA-296), [~~DATAJPA-327~~](https://jira.springsource.org/browse/DATAJPA-327) - Case insensitive sorting.

### RC1
* [~~DATAJPA-170~~](https://jira.springsource.org/browse/DATAJPA-170), [~~DATAJPA-368~~](https://jira.springsource.org/browse/DATAJPA-368) - Support for SpEL expressions in manually defined queries.
* [~~DATAJPA-348~~](https://jira.springsource.org/browse/DATAJPA-348), [~~DATAJPA-269~~](https://jira.springsource.org/browse/DATAJPA-269) - Improvements in handling of `@IdClass`
* [~~DATAJPA-346~~](https://jira.springsource.org/browse/DATAJPA-346) - EclipseLink specific fix to avoid full joins on adding sort options to a query.
* [~~DATAJPA-107~~](https://jira.springsource.org/browse/DATAJPA-107) - Support for `TemporalType` on query parameter binding.
* [~~DATAJPA-353~~](https://jira.springsource.org/browse/DATAJPA-353) - `ClassPathScanningPersistenceUnitPostProcessor` now returns mapping file paths as defined in the JPA spec.

### GA
* [~~DATAJPA-388~~](https://jira.springsource.org/browse/DATAJPA-388) - Added support for @Alternative in `EntityManager` selection.

## Spring Data MongoDB - 1.3
### M1
* [~~DATAMONGO-636~~](https://jira.springsource.org/browse/DATAMONGO-636) - Support for `count…By(…)` in derived queries.
* [~~DATAMONGO-657~~](https://jira.springsource.org/browse/DATAMONGO-657) - DBRefs as `Map` values.
* [~~DATAMONGO-569~~](https://jira.springsource.org/browse/DATAMONGO-569) - Background attributes for `@Indexed` and `@CompoundIndex`.
* [~~DATAMONGO-628~~](https://jira.springsource.org/browse/DATAMONGO-628) - XML namespace elements for `MongoTemplate` and `GridFsTemplate`.
* [~~DATAMONGO-607~~](https://jira.springsource.org/browse/DATAMONGO-607) - Strategy for abbreviating field names.

### RC1
* [DATAMONGO-586](https://jira.springsource.org/browse/DATAMONGO-586) - Support for MongoDB aggregation framework.
* [~~DATAMONGO-721~~](https://jira.springsource.org/browse/DATAMONGO-721) - Improved storage of type information in update cases.
* [~~DATAMONGO-709~~](https://jira.springsource.org/browse/DATAMONGO-709) - Added support for restricting queries to find only documents of a given type.

## Spring Data Neo4j - 2.3
### M1
* [~~DATAGRAPH-351~~](https://jira.springsource.org/browse/DATAGRAPH-351) - `AnnotationBasedPersistentProperty` (to benefit from annotation caching introduced in Spring Data Commons).

### RC1
* [~~DATAGRAPH-345~~](https://jira.springsource.org/browse/DATAGRAPH-345) - Support for `count…By(…)` in derived queries.
* Support for type type safe query methods on repositories.

### TODO
* [DATAGRAPH-341](https://jira.springsource.org/browse/DATAGRAPH-341) - Support for `@PersistenceConstructor`.
* [DATAGRAPH-340](https://jira.springsource.org/browse/DATAGRAPH-340) - CDI integration.

# Optional modules

## Spring Data Solr - 1.0
### RC2
* [~~DATASOLR-87~~](https://jira.springsource.org/browse/DATASOLR-87) - Extensible document mapping.
* [~~DATASOLR-58~~](https://jira.springsource.org/browse/DATASOLR-58) - Boost query terms via `@Boost` in derived queries.
* [~~DATASOLR-43~~](https://jira.springsource.org/browse/DATASOLR-43) - Limit query execution time via `timeAllowed` in `@Query`.
* [~~DATASOLR-42~~](https://jira.springsource.org/browse/DATASOLR-42) - Support for `join`.
* [~~DATASOLR-60~~](https://jira.springsource.org/browse/DATASOLR-60) - Support highlighting of query results.