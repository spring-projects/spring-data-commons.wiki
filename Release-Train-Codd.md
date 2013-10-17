This page contains a list of the most significant features and bugfixes implemented in the Spring Data Codd release train that will *not* be back-ported into Babbage service releases.

* M1 - end of Oct, 2013 (tbc)
* RC1 - end of Nov, 2013 (tbc)
* GA - Dec, 2013 (tbc)

## Participating modules
* Spring Data Commons 1.7
* Spring Data JPA 1.5
* Spring Data MongoDB 1.4
* Spring Data Neo4j 2.4
* Spring Data Solr 1.1 (tbc)
* Spring Data REST 2.0 (tbc)

## Spring Data Commons - 1.7

### M1
* [~~DATACMNS-364~~](https://jira.springsource.org/browse/DATACMNS-364) - Ability to override CRUD methods with manually defined query.

## Spring Data JPA - 1.5

### M1
* [~~DATAJPA-398~~](https://jira.springsource.org/browse/DATAJPA-398) - Ability to override CRUD methods with manually defined query.
* [~~DATAJPA-83~~](https://jira.springsource.org/browse/DATAJPA-83) - Added getOne(…) to `JpaRepository` (to expose `EntityManager.getReference(…)`).


## Spring Data MongoDB - 1.4

### M1
* [~~DATAMONGO-760~~](https://jira.springsource.org/browse/DATAMONGO-760) - Ability to override CRUD methods with manually defined query.
* [~~DATAMONGO-766~~](https://jira.springsource.org/browse/DATAMONGO-766) - Support for nested field references through @Field.
* [~~DATAMONGO-770~~](https://jira.springsource.org/browse/DATAMONGO-770) - Support for IgnoreCase in query derivation.
* [~~DATAMONGO-774~~](https://jira.springsource.org/browse/DATAMONGO-774) - Support for SpEL expressions in aggregation framework support.

## Spring Data Neo4j - 2.4

### M1
* [~~DATAGRAPH-392~~](https://jira.springsource.org/browse/DATAGRAPH-392) - Ability to override CRUD methods with manually defined query.
* [~~DATAGRAPH-340~~](https://jira.springsource.org/browse/DATAGRAPH-340) - CDI integration.

### TODO
* Support for type type safe query methods on repositories.
* [DATAGRAPH-341](https://jira.springsource.org/browse/DATAGRAPH-341) - Support for `@PersistenceConstructor`.


## Spring Data Solr - 1.1
## Spring Data REST - 2.0