Since JOPA **0.15.0**

Multilingual string attributes allow JOPA object model to access language tagged string values ([RDF `langString`](https://www.w3.org/TR/rdf11-concepts/#section-Graph-Literal) datatype).

This support consist of two important classes on JOPA and OntoDriver level
* `LangString` represents a string with language tag on the OntoDriver API level. That is, RDF `langString` values like `"test"@en` will be represented by a [`LangString`](https://kbss.felk.cvut.cz/jenkins/view/Java%20Tools/job/jopa-stable/javadoc/cz/cvut/kbss/ontodriver/model/LangString.html) instance.
* `MultilingualString` represents all available translations of a string value on the object model level in JOPA. In short, multiple `LangString` values (of a single property) are mapped into a single [`MultilingualString`](https://kbss.felk.cvut.cz/jenkins/view/Java%20Tools/job/jopa-stable/javadoc/cz/cvut/kbss/jopa/model/MultilingualString.html) instance.

Probably the best way to illustrate how this support works is by an example, so here's one.

## Example

#### Ontology Level

```Turtle
ex:a a ex:ClassA ;
rdfs:label "Building"@en , "Stavba"@cs , "Bau, der"@de .
```

### OntoDriver Level

Maps to four `Axiom` instances:
```Java
final Axiom<NamedResource> classAssertion;
final Axiom<LangString> enLabel;
final Axiom<LangString> csLabel;
final Axiom<LangString> deLabel;
```

### Object Model

```Java
@OWLClass(iri = "ex:a")
public class ClassA {

@Id
private URI id;

@OWLDataProperty(iri = "rdfs:label")
private MultilingualString label;

// ...
}