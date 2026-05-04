Query results can be mapped to objects in a couple of ways.

Note that currently only SPARQL queries are supported.

## TypedQuery Result Mapping

### Entity Mapping
By default, `TypedQuery` results are directly mapped to entities. The query should select only the entity identifier, JOPA will take care of loading the corresponding entity based on the query result type.

A find all query can thus look like this:
```Java
List<Person> result = em.createNativeQuery("SELECT ?x WHERE { ?x a foaf:Person . }", Person.class).getResultList();
```
What this does is that it runs the query and then loads the entity for each result row (basically corresponding to calling `EntityManager.find`).

### Direct Mapping to Entity Attributes

Since version **2.9.0**, JOPA can also map query results directly to an entity, without making any additional calls. This approach requires the query to project variables whose names correspond to the target entity attributes. So, for example:

```Java
List<Person> result = em.createNativeQuery("""
                                              SELECT ?x ?firstName ?lastName ?username WHERE {
                                                ?x a foaf:Person ;
                                                  foaf:givenName ?firstName ;
                                                  foaf:familyName ?lastName ;
                                                  foaf:accountName ?username ;
                                                  a ?types .
                                              }""", Person.class).getResultList();
```

This has the advantage of not requiring additional repository calls. However, note that this also has possible drawbacks:

* Queries are by default run with inference, so the result may contain unintentional inferred data
* If entity data are in named graphs, the query must specify them
* If any of the attributes may be without value, the query must use `OPTIONAL` to specify that
* The mapping does not extend to references, only the root entity can be mapped like this

It is thus generally advised to not use the results of such queries in update transactions.

### Other Types
`TypedQuery` results can be also mapped to other, non-entity types. This mainly applies to primitive type wrappers, `String` or identifier types - `URI` and `URL`.

An example is a ASK query result mapping:
```Java
Boolean exists = em.createNativeQuery("ASK { ?x a foaf:Person . }", Boolean.class).getSingleResult();
```

## SPARQL Result Set Mapping
JOPA also allows to map query results to non-entity objects or provide a custom mapping where, for example, object attributes can be fetched directly in the query. This is achieved using the `SparqlResultSetMapping` annotation, which works similarly to `SqlResultSetMapping` in JPA.

For instance, using a constructor mapping, an object can be constructed from the query projection variables by using the following mapping:
```Java
@SparqlResultSetMapping(name = "RdfsResource", 
   classes = {@ConstructorResult(targetClass = RdfsResource.class,
                                 variables = {                                                                   
                  @VariableResult(name = "uri", type = URI.class),
                  @VariableResult(name = "label", type = String.class),
                  @VariableResult(name = "comment", type = String.class)})})
```
A corresponding constructor must exist in the target class:
```Java
public RdfsResource(URI uri, String label, String comment) {
        this.uri = uri;
        this.label = label;
        this.comment = comment;
    }
```
Other means of using `SparqlResultSetMapping` include mapping to entities and variable mapping, again, similar to JPA. More info can be found in Javadoc.
