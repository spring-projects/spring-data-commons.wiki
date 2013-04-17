The following tables provide a quick overview over the features available in the various Spring Data modules. The symbols are used as follows

* <code>-</code> - not (yet) available
* <code>+</code> - available
* <code>o</code> - inadequate

## Official modules

<table>
    <thead>
        <tr>
            <th></th>
            <th>SD Commons</th>
            <th>SD JPA</th>
            <th>SD MongoDB</th>
            <th>SD Neo4j</th>
            <th>SD Gemfire</th>
            <th>SD Redis</th>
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
            <th>JavaConfig support</th>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>o</code></td>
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
            <td rowspan="5"><code>o</code></td>
        </tr>
        <tr>
            <th>CRUD implementation</th>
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
        </tr>
        <tr>
            <th>Pagination support</th>
            <td><code>o</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>o</code></td>
        </tr>
        <tr>
            <th>CDI integration</th>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>o</code></td>
            <td><code>o</code></td>
        </tr>
    </tbod>
</table>

<sup>1</sup> - Basic mapping only (id mapping).

## Community lead modules

<table>
    <thead>
        <tr>
            <th></th>
            <th>SD Solr</th>
            <th>SD Elasticsearch</th>
            <th>SD Couchbase</th>
            <th>SD FuzzyDB</th>
        <tr>
    </thead>
    <tbody>
        <tr>
            <th>Mapping subsystem</th>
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
        </tr>
        <tr>
            <th>Spring XML namespace</th>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
            <td><code>+</code></td>
        </tr>
        <tr>
            <th>JavaConfig support</th>
            <td><code>+</code></td>
            <td><code>-</code></td>
            <td><code>-</code></td>
            <td><code>-</code></td>
        </tr>
        <tr>
            <th>Auditing</th>
            <td><code>-</code></td>
            <td><code>-</code></td>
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
            <td><code>+</code></td>
            <td><code>+</code></td>
        </tr>
        <tr>
            <th>CRUD implementation</th>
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
        </tr>
        <tr>
            <th>Pagination support</th>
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
            <td><code>-</code></td>
        </tr>
    </tbod>
</table>