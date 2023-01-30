The following tables provide a quick overview over the features available in the various Spring Data modules. The symbols are used as follows

* :o:- not (yet) available
* :white_check_mark: - available
* :grey_exclamation: - doesn't make sense in the context of this module

## Official modules

<table>
    <thead>
        <tr>
            <th></th>
            <th><a href="https://github.com/spring-projects/spring-data-commons">Commons</a></th>
            <th><a href="https://github.com/spring-projects/spring-data-jpa">JPA</a></th>
            <th><a href="https://github.com/spring-projects/spring-data-mongodb">MongoDB</a></th>
            <th><a href="https://github.com/spring-projects/spring-data-gemfire">Gemfire</a></th>
            <th><a href="https://github.com/spring-projects/spring-data-redis">Redis</a></th>
            <th><a href="https://github.com/spring-projects/spring-data-cassandra">Cassandra</a></th>
        <tr>
    </thead>
    <tbody>
        <tr>
            <th>Mapping subsystem</th>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:<sup>1</sup></td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
        </tr>
        <tr>
            <th>Template API</th>
            <td>:grey_exclamation:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
        </tr>
        <tr>
            <th>Spring XML namespace</th>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
        </tr>
        <tr>
            <th>Auditing</th>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:o:</td>
            <td>:grey_exclamation:</td>
            <td>:white_check_mark:</td>
        </tr>
        <tr>
            <th colspan="7">Repositories</th>
        </tr>
        <tr>
            <th>General support</th>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
        </tr>
        <tr>
            <th>CRUD implementation</th>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
        </tr>
        <tr>
            <th>Declarative query methods</th>
            <td>:grey_exclamation:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
        </tr>
        <tr>
            <th>Pagination support</th>
            <td><code>o</code></td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:grey_exclamation:</td>
            <td>:grey_exclamation:</td>
            <td>:white_check_mark:</td>
        </tr>
        <tr>
            <th>JavaConfig support</th>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
        </tr>
        <tr>
            <th>CDI integration</th>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td><code>o</code></td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
        </tr>
    </tbod>
</table>

<sup>1</sup> - Basic mapping only (id mapping).

## Community lead modules

<table>
    <thead>
        <tr>
            <th></th>
            <th><a href="https://github.com/spring-projects/spring-data-elasticsearch">Elasticsearch</a></th>
            <th><a href="https://github.com/spring-projects/spring-data-couchbase">Couchbase</a></th>
            <th><a href="https://github.com/spring-projects/spring-data-neo4j">Neo4j</a></th>
            <th><a href="https://github.com/whirlwind-match/fuzzydb-spring">SD FuzzyDB</a></th>
        <tr>
    </thead>
    <tbody>
        <tr>
            <th>Mapping subsystem</th>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
        </tr>
        <tr>
            <th>Template API</th>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
        </tr>
        <tr>
            <th>Spring XML namespace</th>
            <td>:white_check_mark:</td>
            <td>:o:</td>
            <td>:o:</td>
            <td>:white_check_mark:</td>
        </tr>
        <tr>
            <th>Auditing</th>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:o:</td>
        </tr>
        <tr>
            <th colspan="5">Repositories</th>
        </tr>
        <tr>
            <th>General support</th>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:o:</td>
        </tr>
        <tr>
            <th>CRUD implementation</th>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:o:</td>
        </tr>
        <tr>
            <th>Declarative query methods</th>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:o:</td>
        </tr>
        <tr>
            <th>Pagination support</th>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:o:</td>
        </tr>
        <tr>
            <th>JavaConfig support</th>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
        </tr>
        <tr>
            <th>CDI integration</th>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:o:</td>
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