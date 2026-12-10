The **Semantic Object Query Language (SOQL)** is JOPA's query language for querying the mapped object model. It uses entity names and Java attribute names instead of RDF class and property IRIs. Its syntax resembles JPQL, with additional constructs for RDF datasets, named graphs, and remote SPARQL services.

SOQL supports read-only `SELECT` and `ASK` queries. It is not a complete implementation of JPQL or SPARQL. Use native SPARQL queries when you need features outside the supported syntax described below.

## Contents

- [Quick start](#quick-start)
- [Query structure](#query-structure)
- [Entities, paths, and joins](#entities-paths-and-joins)
- [Selecting results](#selecting-results)
- [Conditions and operators](#conditions-and-operators)
- [Functions and arithmetic](#functions-and-arithmetic)
- [Ordering and grouping](#ordering-and-grouping)
- [Datasets and named graphs](#datasets-and-named-graphs)
- [Optional conditions](#optional-conditions)
- [Remote services](#remote-services)
- [Parameters and RDF values](#parameters-and-rdf-values)
- [Limitations and compatibility](#limitations-and-compatibility)

## Quick start

Create a SOQL query with `EntityManager.createQuery`:

```java
List<Person> people = em.createQuery(
        "SELECT p FROM Person p WHERE p.username = :username", Person.class)
    .setParameter("username", "alice")
    .getResultList();
```

`Person` is a mapped entity name, `p` is its query alias, and `username` is a mapped Java attribute. The parameter name passed to `setParameter` does not include the colon.

Examples on this page assume entities such as `Person`, `Phone`, and `Term`, with the attributes shown in each query. Adapt these names to your own mappings.

```sql
SELECT p FROM Person p
```

```sql
SELECT p FROM Person p WHERE p.phone.number = :phoneNumber
```

```sql
SELECT p FROM Person p WHERE p.age >= :minimumAge ORDER BY p.age DESC
```

```sql
ASK FROM Person p WHERE p.username = :username
```

## Query structure

The following is a syntax outline, not a query to execute. Square brackets indicate optional parts; `...` indicates repetition.

```text
SELECT [DISTINCT] selection
FROM EntityName alias [JOIN path joinAlias ...]
[USING [NAMED] graph ...]
[WHERE condition]
[GROUP BY path, ...]
[ORDER BY path [ASC | DESC], ...]
```

```text
ASK FROM EntityName alias [JOIN path joinAlias ...]
[USING [NAMED] graph ...]
[WHERE condition]
```

- A `SELECT` selection is a single entity alias, attribute path, or `COUNT` expression.
- `ASK` tests whether at least one match exists and returns a Boolean result. It has no selection, grouping, or ordering clause.
- The `FROM` clause declares one root entity and its required alias. Additional aliases are introduced through `JOIN`.
- Clauses must appear in the order shown above.
- Write keywords and function names in uppercase, as shown in the examples. Entity names, aliases, attribute names, and parameter names must match their declarations.
- Use simple identifiers consisting of letters, digits, and underscores, starting with a letter or underscore. Avoid keywords as identifiers.
- Use single- or double-quoted string literals, for example `'alice'` or `"alice"`. Prefer parameters for values containing quotes, backslashes, or other special characters.
- The examples use single-line query strings separated by spaces. For Java source formatting, concatenate string fragments with spaces between them.

## Entities, paths, and joins

### Entity and attribute names

Use the mapped entity name, not an RDF class IRI or a fully qualified Java class name. Attribute paths use the names of mapped Java attributes:

```sql
SELECT p FROM Person p WHERE p.username = :username
```

An entity's name is its Java class's simple name.

### Navigating relationships

Dot-separated paths navigate mapped relationships:

```sql
SELECT p FROM Person p WHERE p.phone.number = :phoneNumber
```

Paths may traverse multiple relationships. Navigation through an entity-valued collection is also supported: the condition can match a related collection element. Ordinary path conditions require a matching path and value; an absent property does not satisfy such a condition.

### Explicit joins

Use `JOIN` to give a related entity its own alias:

```sql
SELECT p FROM Person p JOIN p.phone ph WHERE ph.number = :phoneNumber
```

Joins can be chained:

```sql
SELECT p FROM Person p JOIN p.manager m JOIN m.phone ph WHERE ph.number = :phoneNumber
```

`JOIN` is an inner join: the relationship must exist. Its path must reference an entity, including an entity-valued collection, rather than a literal-valued attribute.

Separate joins over the same collection allow conditions on independently matched elements. For example, assuming `Team.members` is an entity-valued collection:

```sql
SELECT DISTINCT t FROM Team t JOIN t.members a JOIN t.members b WHERE a.username = :firstUser AND b.username = :secondUser
```

This looks for teams containing both specified users. The two aliases are not required to identify different members.

### Identifiers and types

Refer to an identifier by its actual mapped Java attribute name. If `Person` declares its identifier as `uri`:

```sql
SELECT p FROM Person p WHERE p.uri = :personIri
```

Bind an IRI value, such as a `java.net.URI`, rather than a string containing the IRI. Identifiers of related entities can also be referenced, for example `p.phone.uri`.

If an entity declares an attribute annotated with `@Types`, that attribute can be queried by its Java name:

```sql
SELECT p FROM Person p WHERE :adminType MEMBER OF p.types
```

Here `types` is an example attribute name, not a reserved SOQL property.

## Selecting results

### Entities and attributes

Select an entity alias to retrieve entities:

```sql
SELECT p FROM Person p WHERE p.age >= :minimumAge
```

Select an attribute path to retrieve its values instead:

```sql
SELECT p.username FROM Person p
```

```java
List<String> usernames = em.createQuery(
        "SELECT p.username FROM Person p", String.class)
    .getResultList();
```

A projected path must exist to contribute a result. Projecting a collection-valued attribute produces matching values, not a collection object for each root entity.

Only one selection is supported; do not use comma-separated projections, constructor expressions, or `SELECT *`.

### Duplicate elimination

Use `DISTINCT` to request distinct selected values:

```sql
SELECT DISTINCT p FROM Person p JOIN p.phone ph WHERE ph.number LIKE :prefix
```

This is useful when relationships or collection elements can produce multiple matches for the same selected value.

### Counting

`COUNT` is the supported aggregate function:

```sql
SELECT COUNT(p) FROM Person p WHERE p.age >= :minimumAge
```

```sql
SELECT COUNT(DISTINCT p) FROM Person p JOIN p.phone ph WHERE ph.number LIKE :prefix
```

`COUNT(p)` counts matches; `COUNT(DISTINCT p)` counts distinct selected entities. `SELECT DISTINCT COUNT(p)` does **not** mean the same thing as `COUNT(DISTINCT p)`: the former applies duplicate elimination to the aggregate result, not its input.

For example, request a numeric result through the typed query API:

```java
Integer count = em.createQuery(
        "SELECT COUNT(p) FROM Person p", Integer.class)
    .getSingleResult();
```

### Existence checks

Use `ASK` when you only need to know whether a match exists:

```java
Boolean exists = em.createQuery(
        "ASK FROM Person p WHERE p.username = :username", Boolean.class)
    .setParameter("username", "alice")
    .getSingleResult();
```

## Conditions and operators

### Comparison and Boolean operators

Supported comparison operators are `=`, `<>` (or `!=`), `<`, `<=`, `>`, and `>=`.

Combine conditions with `AND`, `OR`, and prefix `NOT`. Precedence is **`NOT`, then `AND`, then `OR`**. Parentheses override the default grouping:

```sql
SELECT p FROM Person p WHERE (p.age < :minimum OR p.age > :maximum) AND p.username = :username
```

```sql
SELECT p FROM Person p WHERE NOT (p.age < :minimum OR p.age > :maximum)
```

### Negation and missing properties

Prefix `NOT` means that the enclosed condition has no match. This matters when RDF properties are absent:

```sql
SELECT p FROM Person p WHERE NOT p.username = :excluded
```

This includes people with no `username`, as well as people for whom the excluded username does not match.

In contrast:

```sql
SELECT p FROM Person p WHERE p.username <> :excluded
```

requires a username value that differs from the parameter. It does not include people solely because they have no username. For multivalued properties, a differing value can satisfy `<>` even if another value equals the excluded value. Use prefix `NOT` when the intention is to exclude any matching occurrence.

### Value lists: `IN`

Use `IN` or `NOT IN` to compare an attribute with a list of values:

```sql
SELECT p FROM Person p WHERE p.username IN ('alice', 'bob')
```

```sql
SELECT p FROM Person p WHERE p.username NOT IN (:firstUser, :secondUser)
```

A collection-valued parameter can supply the list:

```java
List<Person> people = em.createQuery(
        "SELECT p FROM Person p WHERE p.username IN :usernames", Person.class)
    .setParameter("usernames", List.of("alice", "bob"))
    .getResultList();
```

`NOT IN` still requires a value for the compared path; it is not a test for a missing property.

### Collection membership: `MEMBER OF`

Use `MEMBER OF` to test whether an element belongs to a mapped collection, and `NOT MEMBER OF` to test its absence:

```sql
SELECT t FROM Team t WHERE :person MEMBER OF t.members
```

```sql
SELECT t FROM Team t WHERE :person NOT MEMBER OF t.members
```

Membership supports mapped collections, including RDF containers and RDF collections/lists, and attributes annotated with `@Types`. Bind a value compatible with the element mapping, such as an entity instance or its IRI for an entity-valued collection.

`IN` and `MEMBER OF` have different roles: `p.username IN :usernames` compares an attribute to a supplied list; `:person MEMBER OF t.members` tests an element against a collection stored on an entity.

### Text patterns: `LIKE` and `REGEX`

`LIKE` and `NOT LIKE` use the following wildcard rules:

| Pattern element | Meaning |
| --- | --- |
| `%` | Any sequence of characters, including an empty sequence |
| `_` | Exactly one character |
| `\%`, `\_` | Literal percent sign or underscore |
| Other characters | Literal characters, not regular-expression operators |

```sql
SELECT p FROM Person p WHERE p.username LIKE :pattern
```

For example, bind `"ali%"` as a pattern. In Java strings, double a backslash when escaping a wildcard: `"user\\_%"` represents the pattern `user\_%`.

Matching is case-sensitive by default. Normalize case explicitly when needed:

```sql
SELECT p FROM Person p WHERE LOWER(p.username) LIKE :lowercasePattern
```

For regular expressions, use `REGEX(value, pattern)` or `REGEX(value, pattern, flags)`:

```sql
SELECT p FROM Person p WHERE REGEX(p.username, :pattern, 'i')
```

The optional flags follow SPARQL regular-expression semantics; `i` enables case-insensitive matching. Use anchors such as `^` and `$` when you need explicit start/end boundaries. Prefer parameters for regex patterns to avoid query-string escaping issues.

**Matching boundaries:** currently, `LIKE` does not implicitly enforce whole-string matching. Do not rely on it for strict JPQL-style start/end boundaries; use an anchored `REGEX`, such as `^alice$`, when those boundaries matter.

## Functions and arithmetic

Functions can be used in conditions and nested where their argument types permit. They are not general-purpose expressions for the `SELECT`, `ORDER BY`, or `GROUP BY` clauses.

| Function | Description |
| --- | --- |
| `LOWER(text)` | Convert text to lowercase |
| `UPPER(text)` | Convert text to uppercase |
| `LENGTH(text)` | Return the number of characters |
| `CONCAT(left, right)` | Concatenate two strings; exactly two arguments |
| `LANG(path)` | Return the language tag of a literal, or an empty string for a literal without a language tag |
| `LANGMATCHES(tag, range)` | Test a language tag against a language range |
| `ABS(number)` | Absolute value |
| `ROUND(number)` | Round to the nearest integer, following SPARQL semantics |
| `CEIL(number)` | Smallest integer greater than or equal to the argument |
| `FLOOR(number)` | Largest integer less than or equal to the argument |
| `REGEX(text, pattern [, flags])` | Test a regular expression |

Examples:

```sql
SELECT p FROM Person p WHERE LENGTH(p.username) >= :minimumLength
```

```sql
SELECT p FROM Person p WHERE CONCAT(p.firstName, p.lastName) = :fullName
```

`CONCAT` does not insert a separator automatically.

```sql
SELECT t FROM Term t WHERE LANG(t.label) = :language
```

```sql
SELECT t FROM Term t WHERE LANGMATCHES(LANG(t.label), :languageRange)
```

For instance, the range `en` matches both `en` and `en-GB`. `LANG` with equality tests a specific language tag instead of a language range.

Numeric conditions support `+`, `-`, `*`, `/`, unary `+` and `-`, and parentheses. Multiplication and division take precedence over addition and subtraction:

```sql
SELECT p FROM Person p WHERE (p.age + :increment) * 2 >= :threshold
```

```sql
SELECT p FROM Person p WHERE ABS(p.age - :targetAge) <= :tolerance
```

Prefer parameters for numeric values, especially decimals, to avoid limitations of numeric literal syntax.

## Ordering and grouping

### `ORDER BY`

Order by one or more paths. The default direction is ascending (`ASC`):

```sql
SELECT p FROM Person p ORDER BY p.age DESC, p.username ASC
```

Nested paths and identifiers may also be used. Ordering does not require the path to occur in `WHERE`.

An ordering path that is not otherwise bound must have a matching value; ordering by an absent property can therefore exclude an entity. Do not assume SQL-style handling of missing values.

For pagination, use the query API's `setFirstResult` and `setMaxResults` methods rather than SQL `LIMIT` or `OFFSET` clauses. Include an appropriate ordering when stable page boundaries are needed.

### `GROUP BY`

Group by one or more attribute paths:

```sql
SELECT COUNT(p) FROM Person p GROUP BY p.age
```

This returns a count for each age group, not one overall count. Because multiple projections are not supported, the group key cannot be selected alongside the count. Result ordering is unspecified without `ORDER BY`.

Grouping follows SPARQL aggregate rules. Select an aggregate when grouping; selecting a whole entity while grouping only by one of its attributes is not a portable valid aggregate query. `HAVING` is not supported.

## Datasets and named graphs

SOQL distinguishes **choosing the dataset** from **matching conditions inside a named graph**.

### `USING` and `USING NAMED`

Place dataset clauses after `FROM` and any joins, before `WHERE`:

```sql
SELECT p FROM Person p USING :peopleGraph WHERE p.username = :username
```

- `USING graph` makes that graph part of the query's default graph, corresponding to SPARQL `FROM`.
- `USING NAMED graph` makes a graph available as a named graph, corresponding to SPARQL `FROM NAMED`. It does not make that graph the default graph.
- Dataset clauses can be repeated to include several graphs.
- A graph is either a named parameter bound to an IRI or an IRI enclosed in angle brackets, for example `<http://example.org/people>`.
- Without dataset clauses, the repository's configured dataset applies.

```sql
SELECT p FROM Person p USING :firstGraph USING :secondGraph WHERE p.age >= :minimumAge
```

### `GRAPH`

Use `GRAPH graph (condition)` inside `WHERE` to evaluate that condition in a named graph. SOQL uses **parentheses**, not SPARQL braces:

```sql
SELECT p FROM Person p WHERE GRAPH :detailsGraph (p.username = :username)
```

The root entity still needs its type match in the query's default graph. `GRAPH` changes the scope of its enclosed condition, not the entire query.

To explicitly choose both the default and named graphs:

```sql
SELECT p FROM Person p USING :peopleGraph USING NAMED :detailsGraph WHERE GRAPH :detailsGraph (p.username = :username)
```

Here the entity's type is matched in `peopleGraph`, while the username condition is matched in `detailsGraph`. Supplying only `USING NAMED` does not supply a default graph for the root type match.

## Optional conditions

`OPTIONAL (condition)` attempts to match a condition without discarding the required matches when it fails:

```sql
SELECT p FROM Person p WHERE p.age >= :minimumAge AND OPTIONAL (p.phone.number = :phoneNumber)
```

The age condition is required. The phone condition is optional: people without that phone number, including people without a phone, remain eligible.

Consequently, an optional condition alone is **not a filter**:

```sql
SELECT p FROM Person p WHERE OPTIONAL (p.username = :username)
```

This does not restrict results to people with that username. Optional matching also does not change entity fetch settings or guarantee that a projected, joined, or ordered path becomes optional elsewhere in the query.

Optional conditions can contain nested Boolean conditions, `GRAPH`, or `SERVICE` expressions:

```sql
SELECT p FROM Person p WHERE OPTIONAL (GRAPH :detailsGraph (p.username = :username))
```

## Remote services

Use `SERVICE endpoint (condition)` to evaluate a condition against a remote SPARQL endpoint:

```sql
SELECT p FROM Person p WHERE SERVICE :endpoint (p.username = :username)
```

The endpoint is an IRI parameter or an angle-bracketed IRI. The remote condition still uses mapped entity attribute names.

`SERVICE SILENT` suppresses service-evaluation failures according to SPARQL semantics:

```sql
SELECT p FROM Person p WHERE SERVICE SILENT :endpoint (p.username = :username)
```

`SILENT` is not the same as `OPTIONAL`: it handles service failures, not a successful service call that returns no matches. Use `OPTIONAL` when a missing remote match must not eliminate a required result:

```sql
SELECT p FROM Person p WHERE OPTIONAL (SERVICE :endpoint (p.username = :username))
```

The root entity's type match remains in the local query dataset. `SERVICE` does not provide federated entity management: entities are still assumed to be local, and entity updates are applied locally, not to the remote service. Availability of remote querying depends on the underlying repository and its service-access configuration.

## Parameters and RDF values

Use named parameters (`:name`) and bind them through `setParameter`. Positional parameters such as `?1` are not part of SOQL syntax.

Choose values compatible with the mapping:

- **IRIs:** use `URI` or another supported IRI representation for identifiers, graph names, endpoints, and object-property values. An ordinary Java string is a literal, not an IRI.
- **Entity references:** entity instances can be used as parameters where entity references are expected; their identifiers are used for matching.
- **Collections:** bind a collection for an `IN` list.
- **Language-tagged strings:** include the language tag when matching an RDF language-tagged literal.

For example:

```java
List<Term> terms = em.createQuery(
        "SELECT t FROM Term t WHERE t.label = :label", Term.class)
    .setParameter("label", "Heart", "en")
    .getResultList();
```

Use `LANG` or `LANGMATCHES` when the condition is about the language rather than a particular label value. RDF language tags and datatypes affect value matching; do not assume that a plain string parameter is interchangeable with every RDF literal.

## Limitations and compatibility

SOQL currently does not support:

- Update, insert, or delete statements.
- Multiple selections, tuples, or constructor projections.
- Aggregate functions other than `COUNT`, or `COUNT(*)`.
- Subqueries or `HAVING`.
- Multiple independent roots, arbitrary join conditions (`ON`), or JPQL `LEFT JOIN`/`FETCH JOIN` syntax. Use `JOIN` for mapped entity relationships and `OPTIONAL` for optional condition matching.
- JPQL constructs such as `IS NULL`, `IS EMPTY`, `BETWEEN`, or `LIKE ... ESCAPE`.
- Arbitrary SPARQL syntax or arbitrary function calls. In particular, `SUBSTRING` is not currently available as a usable SOQL function.
- Inline SQL-style pagination clauses; use the query API instead.

SOQL is evaluated over RDF data. Missing properties, multivalued attributes, language tags, dataset selection, and repository capabilities can affect results differently from a relational query.

### Version highlights

| JOPA version | Relevant changes |
| --- | --- |
| 0.20.0 | `IN`, `NOT LIKE`, and alternative inequality operators |
| 0.22.0 | Identifier selection and additional string/numeric functions |
| 1.1.0 | `MEMBER OF` and language-tag queries |
| 2.8.0 | `LANGMATCHES` |
| 2.11.0 | `ASK` and `COUNT(DISTINCT ...)` |
| 2.12.0 | Explicit inner joins using `JOIN` |
| 3.0.0 | `REGEX`; `LIKE` patterns use `%` and `_` wildcards rather than raw regular expressions |
| 3.1.0 | `USING`/`USING NAMED`, `GRAPH`, `OPTIONAL`, and `SERVICE`/`SERVICE SILENT` |

For applications migrating from before 3.0.0, replace regex patterns previously passed to `LIKE` with `REGEX`, or rewrite them using the `LIKE` wildcard rules.
