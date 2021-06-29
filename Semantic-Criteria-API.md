_Since 0.17.0_

The Semantic Criteria API is a programmatic query API based on JPA's Criteria API. It internally translates to [SOQL](https://github.com/kbss-cvut/jopa/wiki/Semantic-Object-Query-Language), so its functionality is currently slightly limited.

Nevertheless, it allows one to dynamically create type-safe queries, utilizing the entity metamodel created by JOPA.

##### Example

```java
EntityManager em = // get an EntityManager instance
CriteriaBuilder cb = em.getCriteriaBuilder();
CriteriaQuery<Integer> query = cb.createQuery(Integer.class);
Root<OWLClassA> root = query.from(Concept.class);
query.select(cb.count(root));
final Integer result = getEntityManager().createQuery(query).getSingleResult();
```
This example gets the count of instances of class `Concept`.

More examples can be found in the `CriteriaRunner` in the jopa-integration-tests module.