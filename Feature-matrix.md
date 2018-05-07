The following tables provide a quick overview over the features available in the various Spring Data modules. The symbols are used as follows

* <code>-</code> - not (yet) available
* <code>+</code> - available
* <code>o</code> - doesn't make sense in the context of this module

## Official modules

<table>
    <thead>
        <tr>
            <th></th>
            <th><a href="https://github.com/SpringSource/spring-data-commons">SD Commons</a></th>
            <th><a href="https://github.com/SpringSource/spring-data-jpa">SD JPA</a></th>
            <th><a href="https://github.com/SpringSource/spring-data-mongodb">SD MongoDB</a></th>
            <th><a href="https://github.com/SpringSource/spring-data-neo4j">SD Neo4j</a></th>
            <th><a href="https://github.com/SpringSource/spring-gemfire">SD Gemfire</a></th>
            <th><a href="https://github.com/SpringSource/spring-data-redis">SD Redis</a></th>
        <tr>
    </thead>
    <tbody>
        <tr>
            <th>Mapping subsystem</th>
            <td><code>+</code></td>            
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td>(<code>+</code>)<sup>1</sup></td>
            <td><code>+</code></td>
        </tr>
        <tr>
            <th>Template API</th>
            <td><code>o</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
        </tr>
        <tr>
            <th>Spring XML namespace</th>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
        </tr>
        <tr>
            <th>Auditing</th>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>-</code></td>
            <td><code>-</code></td>
            <td><code>o</code></td>
        </tr>
        <tr>
            <th colspan="7">Repositories</th>
        </tr>
        <tr>
            <th>General support</th>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
        </tr>
        <tr>
            <th>CRUD implementation</th>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
        </tr>
        <tr>
            <th>Declarative query methods</th>
            <td><code>o</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
        </tr>
        <tr>
            <th>Pagination support</th>
            <td><code>o</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>o</code></td>
            <td><code>o</code></td>
        </tr>
        <tr>
            <th>JavaConfig support</th>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
        </tr>
        <tr>
            <th>CDI integration</th>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>o</code></td>
            <td><code>+</code></td>
        </tr>
    </tbod>
</table>

<sup>1</sup> - Basic mapping only (id mapping).

## Community lead modules

<table>
    <thead>
        <tr>
            <th></th>
            <th><a href="https://github.com/SpringSource/spring-data-solr">SD Solr</a></th>
            <th><a href="https://github.com/BioMedCentralLtd/spring-data-elasticsearch">SD Elasticsearch</a></th>
            <th><a href="https://github.com/SpringSource/spring-data-couchbase">SD Couchbase</a></th>
            <th><a href="https://github.com/whirlwind-match/fuzzydb-spring">SD FuzzyDB</a></th>
            <th><a href="https://github.com/spring-projects/spring-data-cassandra">SD Cassandra</a></th>
        <tr>
    </thead>
    <tbody>
        <tr>
            <th>Mapping subsystem</th>
            <td><code>+</code></td>            
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
        </tr>
        <tr>
            <th>Template API</th>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
        </tr>
        <tr>
            <th>Spring XML namespace</th>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>-</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
        </tr>
        <tr>
            <th>Auditing</th>
            <td><code>-</code></td>
            <td><code>-</code></td>
            <td><code>+</code></td>
            <td><code>-</code></td>
            <td><code>-</code></td>
        </tr>
        <tr>
            <th colspan="5">Repositories</th>
        </tr>
        <tr>
            <th>General support</th>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>-</code></td>
            <td><code>+</code></td>
            <td><code>-</code></td>
        </tr>
        <tr>
            <th>CRUD implementation</th>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>-</code></td>
            <td><code>+</code></td>
            <td><code>-</code></td>
        </tr>
        <tr>
            <th>Declarative query methods</th>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>-</code></td>
            <td><code>-</code></td>
            <td><code>-</code></td>
        </tr>
        <tr>
            <th>Pagination support</th>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>-</code></td>
            <td><code>+</code></td>
            <td><code>-</code></td>
        </tr>
        <tr>
            <th>JavaConfig support</th>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
        </tr>
        <tr>
            <th>CDI integration</th>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>-</code></td>
            <td><code>-</code></td>
            <td><code>+</code></td>
        </tr>
    </tbod>
</table>

## Terms

- **Mapping subsystem** – mapping metadata (`MappingContext`, `PersistentEntity`, `PersistentProperty`) and store-to-object conversion implementation (`EntityConverter`).
- **Template API** – A `…Template` implementation to allow low-level persistence operations taking care of resource management, exception translation and object mapping.
- **Spring XML namespace** – Spring XML namespace support for configuring infrastructure and repositories.
- **Auditing** – support for auditing backing the `@Enable…Auditing` annotation, i.e. support for `@CreatedBy`, `@LastModifeidBy`, `@CreatedDate`, `@LastModifiedDate` annotations on aggregate roots.
- **CRUD implementation** – implementation of `CrudRepository`.
- **Declarative query methods** – support for declaring query methods in repository interfaces either backed by a manually declared query (through `@Query`) or by query derivation.
- **Pagination support** – implementation of `PagingAndSortingRepository` as well as support of `Pageable` in query methods.
- **JavaConfig** – Implementation of configuration integration backing the `@Enable…Repository` annotation.
- **CDI integration** – CDI extension implementation.