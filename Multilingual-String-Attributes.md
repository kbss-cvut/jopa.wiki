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

#### OntoDriver Level

Maps to four `Axiom` instances:
```Java
final Axiom<NamedResource> classAssertion // = ex:a a ex:ClassA 
final Axiom<LangString> enLabel // = ex:a rdfs:label "Building"@en
final Axiom<LangString> csLabel // = ex:a rdfs:label "Budova"@cs 
final Axiom<LangString> deLabel // = ex:a rdfs:label "Bau, der"@en
```

#### Object Model

```Java
@OWLClass(iri = "ex:a")
public class ClassA {

@Id
private URI id;

@OWLDataProperty(iri = "rdfs:label")
private MultilingualString label;

// ...
}

final ClassA a;
// a.id = ex:a
// a.label = en -> "Building", cs -> "Budova", de -> "Bau, der"
```

Multilingual strings are supported both as annotation and data property values.

## Plural Attribute Mapping

Multilingual strings can be also used as values of plural attributes. However, in that case, it is impossible to determine which translations are supposed to be part of the same value (unless a _sequence_ is used to structure the values). Because of this, JOPA will, when loading such attribute values, try to 'fill' translations from the beginning. That is, it will find the first `MultilingualString` instance **not** containing translation in the language being currently processed and add the value to it. If none is found, a new `MultilingualString` instance is created and added to the target collection.

Again, an example will probably best illustrate the principle.

```Turtle
ex:a a ex:ClassA ;
rdfs:label "Building"@en , "Stavba"@cs , "Construction"@en , "Budova"@cs , "Bau, der"@de .
```

```Java
@OWLClass(iri = "ex:a")
public class ClassA {

@Id
private URI id;

@OWLDataProperty(iri = "rdfs:label")
private Set<MultilingualString> label;

// ...
}

final ClassA a;
// a.id = ex:a
```
Now, when loading `a`'s labels, the following sequence of events will occur (assuming the values are loaded in the order written above):

1. Processing "Building"@en, `a.label = [en -> "Building"]`
2. Processing "Stavba"@cs, `a.label = [{en -> "Building", cs -> "Stavba"}]`
3. Processing "Construction"@en, `a.label = [{en -> "Building", cs -> "Stavba"}, {en -> "Construction"}]`
4. Processing "Budova"@en, `a.label = [{en -> "Building", cs -> "Stavba"}, {en -> "Construction", cs -> "Budova"}]`
5. Processing "Bau, der"@de, `a.label = [{en -> "Building", cs -> "Stavba", de -> "Bau, der"}, {en -> "Construction", cs -> "Budova"}]`