The following tables provide a quick overview over the features available in the various Spring Data modules. The symbols are used as follows

* <code>-</code> - not (yet) available
* <code>+</code> - available
* <code>o</code> - inadequate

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