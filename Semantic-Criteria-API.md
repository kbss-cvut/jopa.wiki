The Semantic Criteria API is a programmatic query API based on JPA's Criteria API. It internally translates to [SOQL](https://github.com/kbss-cvut/jopa/wiki/Semantic-Object-Query-Language), so its expressiveness covers the same constructs as SOQL.

The Criteria API allows one to dynamically create type-safe queries, utilizing the entity metamodel created by JOPA. Check out the [SOQL](https://github.com/kbss-cvut/jopa/wiki/Semantic-Object-Query-Language) Wiki page to see the supported constructs.

##### Example

```java
EntityManager em = // get an EntityManager instance
CriteriaBuilder cb = em.getCriteriaBuilder();
CriteriaQuery<Integer> query = cb.createQuery(Integer.class);
Root<Concept> root = query.from(Concept.class);
query.select(cb.count(root));
final Integer result = getEntityManager().createQuery(query).getSingleResult();
```
This example gets the count of instances of class `Concept`.

More examples can be found in the `CriteriaRunner` in the jopa-integration-tests module.