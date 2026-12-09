The **Semantic Object Query Language** (**SOQL**) is an object query language analogous to [JPQL](https://en.wikipedia.org/wiki/Java_Persistence_Query_Language) (or [HQL](https://docs.jboss.org/hibernate/core/3.3/reference/en/html/queryhql.html)) designed for JOPA. Its main purpose is to simplify creation of queries over the object model managed by JOPA. SOQL queries are translated into SPARQL based on the metamodel and executed in a similar manner to the current support for SPARQL in JOPA.

The goal is to support as many features of JPQL as possible, but taking into account the specifics of SPARQL and ontologies.

### Supported Features
* `SELECT`, `ASK` (since **2.11.0**)
* `DISTINCT`
* Join by property path (`p.phone.number`)
* `USING`/`USING NAMED` - corresponds to SPARQL `FROM`/`FROM NAMED` (since **3.1.0**)
* `GRAPH`, `SERVICE` (`SILENT`), `OPTIONAL` (since **3.1.0**)
* `REGEX` (since **3.0.0**), `LIKE` (with semantics corresponding to JPQL since 3.0.0), `AND`, `OR`, `NOT`, (since **0.20.0**) `IN`, (since **1.1.0**) `MEMBER OF`
* `ORDER BY`, `GROUP BY`
* `COUNT`
* Comparison operators - `>`, `<`, `>=`, `<=`, `=`, `<>` (alternatively `!=`)
* Functions on strings - `UPPER`, `LOWER`, `LENGTH` (since **0.22.0**)
* Functions on numbers - `ABS`, `CEIL`, `FLOOR` (since **0.22.0**)
* Selection by identifier (since **0.22.0**)
* Language tag extraction function `LANG` (since **1.1.0**)
* Parentheses in the `WHERE` clause (since **3.1.0**)

**Simple examples:**
* `SELECT p FROM Person p`
* `SELECT p FROM Person p WHERE p.username = :username`
* `SELECT p FROM Person p WHERE NOT p.role = :role`
* `SELECT p FROM Person p WHERE p.username LIKE :username`
* `SELECT p FROM Person p WHERE p.phone.number = :phoneNumber`
* `SELECT p FROM Person p WHERE p.age > :age ORDER BY p.age DESC`
* `SELECT p FROM Person p WHERE p.username IN :authorizedUsers`
* `SELECT p FROM Person p WHERE :adminType MEMBER OF p.types`
* `SELECT t FROM Term t WHERE LANG(t.label) = :uiLanguage`
* `SELECT p FROM Person p USING :defaultGraphIri WHERE p.username = :username`
* `SELECT p FROM Person p USING NAMED :namedGraphIri WHERE GRAPH :namedGraphIri (p.username = :username`)
* `SELECT p FROM Person p WHERE SERVICE :serviceIri (p.username = :username`)
* `ASK FROM Person p WHERE p.age > :age`

See [`SoqlQueryParserTest`](https://github.com/kbss-cvut/jopa/blob/master/jopa-impl/src/test/java/cz/cvut/kbss/jopa/query/soql/SoqlQueryParserTest.java) for more examples.

### TODO
The following features are not implemented, yet:

* Aggregation functions besides `count`
* Complex joins
* Projection of multiple entities or entity attributes -> currently, only an entity (or its count) can be projected from the query
* Inner selects