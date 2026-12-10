The **Semantic Criteria API** is JOPA's programmatic API for building typed queries over the mapped object model. It is especially useful when query conditions depend on user input or application state, and when you want to use metamodel attributes instead of string-based attribute names.

The API is inspired by JPA Criteria, but uses JOPA's own interfaces and supports a subset of JPA's functionality, together with RDF-specific extensions. Queries follow the semantics and restrictions of [Semantic Object Query Language (SOQL)](Semantic-Object-Query-Language). See that page for the meaning of individual query constructs; this guide concentrates on how to use them from Java.

## Contents

- [Getting started](#getting-started)
- [Attribute paths and type safety](#attribute-paths-and-type-safety)
- [Parameters and literal values](#parameters-and-literal-values)
- [Building dynamic conditions](#building-dynamic-conditions)
- [Selecting results and executing queries](#selecting-results-and-executing-queries)
- [Joining related entities](#joining-related-entities)
- [SOQL-to-Criteria reference](#soql-to-criteria-reference)
- [RDF-specific query scopes](#rdf-specific-query-scopes)
- [Supported scope and differences from JPA](#supported-scope-and-differences-from-jpa)

## Getting started

Obtain a `CriteriaBuilder` from an `EntityManager`, create a query with the desired result type, and declare its root entity:

```java
import cz.cvut.kbss.jopa.model.EntityManager;
import cz.cvut.kbss.jopa.model.query.TypedQuery;
import cz.cvut.kbss.jopa.model.query.criteria.CriteriaBuilder;
import cz.cvut.kbss.jopa.model.query.criteria.CriteriaQuery;
import cz.cvut.kbss.jopa.model.query.criteria.Path;
import cz.cvut.kbss.jopa.model.query.criteria.Root;

import java.util.List;
```

Given an `EntityManager em` and a mapped `Person` class:

```java
CriteriaBuilder cb = em.getCriteriaBuilder();
CriteriaQuery<Person> query = cb.createQuery(Person.class);
Root<Person> person = query.from(Person.class);

query.select(person)
    .where(cb.equal(person.getAttr("username"), "alice"))
    .orderBy(cb.asc(person.getAttr("username")));

TypedQuery<Person> executable = em.createQuery(query);
List<Person> people = executable.getResultList();
```

The corresponding SOQL is:

```jpaql
SELECT p FROM Person p WHERE p.username = :username ORDER BY p.username ASC
```

with `username` bound to `"alice"`.

The main types have distinct roles:

| Type | Role |
| --- | --- |
| `CriteriaBuilder` | Creates queries, expressions, predicates, parameters, and ordering specifications |
| `CriteriaQuery<T>` | Describes a query whose result elements have type `T` |
| `Root<X>` | Represents the root entity being queried; its type need not be the result type |
| `Path<X>` | Refers to an entity or mapped attribute |
| `Expression<X>` | Represents a typed value used in a query |
| `Predicate` | Represents a Boolean condition |
| `ParameterExpression<X>` | Declares a parameter whose value is supplied at execution time |
| `TypedQuery<T>` | Binds parameter values, configures execution, and retrieves results |

Examples below assume `cb` and `em` have already been obtained. Entity classes and attributes are illustrative; use your application's mappings.

## Attribute paths and type safety

### String-based paths

Use `getAttr` to refer to a mapped Java attribute:

```java
Path<String> username = person.getAttr("username");
Path<Integer> age = person.getAttr("age");
```

String-based paths are convenient, but attribute names and the requested Java types are not checked by the compiler. Prefer explicit types where useful, and ensure they agree with the entity mapping.

Navigate a relationship by chaining paths:

```java
Path<Phone> phone = person.getAttr("phone");
Path<String> number = phone.getAttr("number");
query.where(cb.equal(number, "123456789"));
```

The equivalent path can also be written as `person.getAttr("phone").getAttr("number")`. Each `getAttr` step names one mapped attribute.

### Static metamodel attributes

For stronger compile-time checking, use generated static metamodel attributes:

```java
Path<String> username = person.getAttr(Person_.username);
query.where(cb.equal(username, "alice"));
```

Here `Person_` is the static metamodel class generated for `Person`. The attribute supplies its declared type, so refactoring and type errors are easier to catch than with string-based paths. See [Static Metamodel](Static-Metamodel) for setup and generation.

Typed paths can be chained as well:

```java
Path<String> number = person.getAttr(Person_.phone).getAttr(Phone_.number);
```

Identifier attributes and `@Types` attributes have dedicated `getAttr` overloads. For example, if the identifier is named `uri`:

```java
query.where(cb.equal(person.getAttr(Person_.uri), personIri));
```

`personIri` should be an IRI value compatible with the mapping, such as `java.net.URI`.

## Parameters and literal values

### Explicit parameters

Declare a parameter with `cb.parameter`, use it in a condition, and bind it on the executable query:

```java
import cz.cvut.kbss.jopa.model.query.criteria.ParameterExpression;
```

```java
CriteriaQuery<Person> query = cb.createQuery(Person.class);
Root<Person> person = query.from(Person.class);
ParameterExpression<String> username = cb.parameter(String.class, "username");

query.select(person).where(cb.equal(person.getAttr("username"), username));

List<Person> people = em.createQuery(query)
    .setParameter(username, "alice")
    .getResultList();
```

A named parameter can also be bound with `.setParameter("username", "alice")`. To avoid managing names yourself, use `cb.parameter(String.class)` and bind through the returned parameter object.

Parameters allow the same query description to be executed with different values. Bind values on each executable query that you create.

### Direct values and literal expressions

Many builder methods accept Java values directly:

```java
Predicate adult = cb.greaterThanOrEqual(person.<Integer>getAttr("age"), 18);
Predicate namedAlice = cb.equal(person.getAttr("username"), "alice");
```

Use `cb.literal(value)` when an expression is required rather than a Java value:

```java
Predicate namedAlice = cb.equal(person.getAttr("username"), cb.literal("alice"));
```

Pass IRIs and entity references using values compatible with the mapping. Do not substitute an ordinary string for an IRI-valued parameter.

### Language-tagged values

For a language-tagged string, use the overload that supplies the language:

```java
Predicate englishLabel = cb.equal(term.getAttr("label"), "Heart", "en");
```

Alternatively, use `cb.literal("Heart", "en")`, or bind an explicit parameter with `.setParameter(labelParameter, "Heart", "en")`.

For language filtering rather than matching a specific literal value:

```java
Predicate english = cb.langMatches(cb.lang(term.<String>getAttr("label")), "en");
```

See the SOQL reference for language-tag and RDF value-matching semantics.

## Building dynamic conditions

Collect predicates and apply them together when optional application filters are present:

```java
import cz.cvut.kbss.jopa.model.query.criteria.Predicate;

import java.util.ArrayList;
```

```java
CriteriaQuery<Person> query = cb.createQuery(Person.class);
Root<Person> person = query.from(Person.class);
List<Predicate> filters = new ArrayList<>();

if (usernameFilter != null) {
    filters.add(cb.equal(person.getAttr("username"), usernameFilter));
}
if (minimumAge != null) {
    filters.add(cb.greaterThanOrEqual(person.<Integer>getAttr("age"), minimumAge));
}

query.select(person).where(filters);
List<Person> people = em.createQuery(query).getResultList();
```

In this example, `usernameFilter` is a nullable `String` and `minimumAge` is a nullable `Integer`. An empty filter list leaves the query unrestricted.

- `where(first, second)` and `where(List<Predicate>)` combine their predicates with **AND**.
- Use `cb.or(...)` to express alternatives and `cb.not(...)` for negation.
- Nest `cb.and(...)`, `cb.or(...)`, and `cb.not(...)` to express grouping explicitly.
- **Calling `where` again replaces the existing restriction; it does not append a filter.** Likewise, repeated calls to `select`, `orderBy`, and `groupBy` replace their previous settings.

For example:

```java
query.where(cb.and(
    cb.or(cb.equal(person.getAttr("username"), "alice"),
          cb.equal(person.getAttr("username"), "bob")),
    cb.greaterThanOrEqual(person.<Integer>getAttr("age"), 18)));
```

Negation follows SOQL semantics, including treatment of missing properties. In particular, `cb.not(cb.equal(...))` is not interchangeable with `cb.notEqual(...)`; see [Negation and missing properties](Semantic-Object-Query-Language#negation-and-missing-properties).

## Selecting results and executing queries

### Entity or attribute results

To retrieve entities, select the root. To retrieve an attribute, choose its Java type as the query result type and select its path:

```java
CriteriaQuery<String> query = cb.createQuery(String.class);
Root<Person> person = query.from(Person.class);
query.select(person.<String>getAttr("username")).distinct();

List<String> usernames = em.createQuery(query).getResultList();
```

`distinct()` is shorthand for `distinct(true)`; `distinct(false)` disables duplicate elimination.

### Counts

JOPA's `count` and `countDistinct` return `Expression<Integer>`, so use `CriteriaQuery<Integer>`:

```java
CriteriaQuery<Integer> query = cb.createQuery(Integer.class);
Root<Concept> concept = query.from(Concept.class);
query.select(cb.count(concept));

Integer count = em.createQuery(query).getSingleResult();
```

Use `cb.countDistinct(concept)` to count distinct entities. Adding `query.distinct()` to a `cb.count(concept)` query does not make the aggregate count distinct inputs.

For grouped counts, use `groupBy` with an attribute path. Only one selection is supported, so a group key cannot be returned alongside its count.

### Existence checks

Create a Boolean query and switch it to an existence query with `ask()`:

```java
CriteriaQuery<Boolean> query = cb.createQuery(Boolean.class);
Root<Person> person = query.from(Person.class);
query.ask().where(cb.equal(person.getAttr("username"), "alice"));

Boolean exists = em.createQuery(query).getSingleResult();
```

Do not set a selection, grouping, or ordering for an `ASK` query.

### Ordering and pagination

Specify one or more orders with `cb.asc` and `cb.desc`:

```java
query.orderBy(cb.desc(person.getAttr("age")), cb.asc(person.getAttr("username")));
```

Apply pagination to the executable `TypedQuery`, not the criteria description:

```java
List<Person> page = em.createQuery(query)
    .setFirstResult(0)
    .setMaxResults(20)
    .getResultList();
```

These snippets assume an entity-result `CriteriaQuery<Person> query`. Use a suitable ordering for stable page boundaries. Ordering by an attribute can require it to exist; see the SOQL reference for missing-value behavior.

## Joining related entities

Use path navigation for simple relationship conditions. Use an explicit `Join` when a related entity needs its own query reference, especially for independent matches over a collection:

```java
import cz.cvut.kbss.jopa.model.query.criteria.Join;
```

```java
CriteriaQuery<Person> query = cb.createQuery(Person.class);
Root<Person> person = query.from(Person.class);
Join<Person, Phone> phone = person.join("phone");

query.select(person).where(cb.equal(phone.getAttr("number"), "123456789"));
```

Metamodel-based overloads accept singular, set, or collection attributes, for example `person.join(Person_.phone)`. Joins may be chained by calling `join` on a previous join.

Only **inner joins** are currently supported. A join requires an entity-valued relationship; it is not a way to join arbitrary literal values. Use `cb.optional(...)` for optional condition matching, not `JoinType.LEFT`.

## SOQL-to-Criteria reference

The table below maps common constructs to the API. `x` and `y` denote suitable expressions or paths; `p` and `q` denote predicates; `value` denotes a compatible Java value. This is a usage reference, not an exhaustive list of overloads.

| SOQL construct | Criteria API |
| --- | --- |
| `SELECT root` or `SELECT root.attribute` | `query.select(root)` or `query.select(path)` |
| `SELECT DISTINCT ...` | `query.distinct()` |
| `COUNT(x)` / `COUNT(DISTINCT x)` | `cb.count(x)` / `cb.countDistinct(x)` |
| `ASK` | `query.ask()` on a Boolean query |
| `x = y` / `x <> y` | `cb.equal(x, y)` / `cb.notEqual(x, y)` |
| `x > y` / `x >= y` | `cb.greaterThan(x, y)` / `cb.greaterThanOrEqual(x, y)` |
| `x < y` / `x <= y` | `cb.lessThan(x, y)` / `cb.lessThanOrEqual(x, y)` |
| `p AND q` / `p OR q` / `NOT p` | `cb.and(p, q)` / `cb.or(p, q)` / `cb.not(p)` |
| `x IN (...)` | `x.in(values)` or `cb.in(x).value(first).value(second)` |
| `x NOT IN (...)` | `cb.notIn(x).value(first).value(second)` |
| `value MEMBER OF collection` | `cb.isMember(value, collectionPath)` |
| `value NOT MEMBER OF collection` | `cb.isNotMember(value, collectionPath)` |
| `x LIKE pattern` / `x NOT LIKE pattern` | `cb.like(x, pattern)` / `cb.notLike(x, pattern)` |
| `REGEX(x, pattern [, flags])` | `cb.regex(x, pattern)` / `cb.regex(x, pattern, flags)` |
| `LOWER(x)` / `UPPER(x)` / `LENGTH(x)` | `cb.lower(x)` / `cb.upper(x)` / `cb.length(x)` |
| `ABS(x)` / `CEIL(x)` / `FLOOR(x)` | `cb.abs(x)` / `cb.ceil(x)` / `cb.floor(x)` |
| `LANG(path)` / `LANGMATCHES(x, range)` | `cb.lang(path)` / `cb.langMatches(x, range)` |
| `GROUP BY path` | `query.groupBy(path)` |
| `ORDER BY path ASC` / `DESC` | `query.orderBy(cb.asc(path))` / `query.orderBy(cb.desc(path))` |
| `USING graph` / `USING NAMED graph` | `query.using(graph)` / `query.usingNamed(graph)` |
| `GRAPH graph (p)` | `cb.graph(graph, p)` |
| `OPTIONAL (p)` | `cb.optional(p)` |
| `SERVICE endpoint (p)` | `cb.service(endpoint, p)` |
| `SERVICE SILENT endpoint (p)` | `cb.serviceSilent(endpoint, p)` |

Use the [SOQL reference](Semantic-Object-Query-Language) for supported patterns, language matching, collection semantics, and aggregate rules. API signatures do not imply that every expression is valid in every clause: for example, ordering and grouping are limited to the paths supported by SOQL.

## RDF-specific query scopes

Dataset methods belong to `CriteriaQuery`; scoped conditions are predicates created by `CriteriaBuilder`.

For example, select entities from one default graph and evaluate a label condition in a named graph:

```java
import java.net.URI;
```

```java
CriteriaQuery<Term> query = cb.createQuery(Term.class);
Root<Term> term = query.from(Term.class);
ParameterExpression<URI> defaultGraph = cb.parameter(URI.class, "defaultGraph");
ParameterExpression<URI> labelsGraph = cb.parameter(URI.class, "labelsGraph");

query.select(term)
    .using(defaultGraph)
    .usingNamed(labelsGraph)
    .where(cb.graph(labelsGraph, cb.equal(term.getAttr("label"), "Heart", "en")));

List<Term> terms = em.createQuery(query)
    .setParameter(defaultGraph, defaultGraphIri)
    .setParameter(labelsGraph, labelsGraphIri)
    .getResultList();
```

Here `defaultGraphIri` and `labelsGraphIri` are application-provided `URI` values. The graph methods also accept IRI values directly. Repeated `using` and `usingNamed` calls add graphs to the dataset.

Scoped predicates can be nested. For example, to make the named-graph label match optional:

```java
query.where(cb.optional(
    cb.graph(labelsGraph, cb.equal(term.getAttr("label"), "Heart", "en"))));
```

`cb.graph`, `cb.optional`, `cb.service`, and `cb.serviceSilent` accept multiple predicates, combining them with AND within that scope. Supply a `cb.or(...)` predicate when alternatives are needed.

An optional condition does not filter out entities when it fails. A graph or service scope does not move the root entity's type match out of the default query dataset. `serviceSilent` handles service failures, not ordinary absence of matches, and service queries do not provide remote entity updates. See [Datasets and named graphs](Semantic-Object-Query-Language#datasets-and-named-graphs), [Optional conditions](Semantic-Object-Query-Language#optional-conditions), and [Remote services](Semantic-Object-Query-Language#remote-services) for details.

## Supported scope and differences from JPA

- Import JOPA interfaces from `cz.cvut.kbss.jopa.model.query.criteria`, not `jakarta.persistence.criteria` or `javax.persistence.criteria`.
- Use `getAttr(...)` for attribute access. Static metamodel paths provide stronger type checking than string-based paths.
- Use one root and one selection per query. Multiple independent roots, tuple/constructor selections, subqueries, and modifying criteria queries are not supported.
- `count` and `countDistinct` return `Integer`, unlike JPA's `Long` counts.
- Only inner joins are supported, even though `JoinType.LEFT` exists in the API. Join `on(...)` restrictions are not supported; place supported conditions in `where(...)`.
- `having(...)` is present in the interface, but `HAVING` is not supported by the current SOQL query language. Do not rely on it for group filtering.
- The builder is not a method-for-method equivalent of either JPA Criteria or all SOQL expressions. For example, it currently has no public builders for SOQL arithmetic, `CONCAT`, or `ROUND`; use a SOQL string when those are needed.
- Query semantics remain RDF-based. Use the SOQL documentation for missing properties, multivalued paths, language tags, graph scope, and repository-dependent capabilities.

For additional working examples, see `CriteriaRunner` in the `jopa-integration-tests` module.
