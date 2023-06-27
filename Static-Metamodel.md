Static metamodel works analogously to [JPA static metamodel](https://hibernate.org/orm/tooling/). It is a set of classes with public static constants representing the metamodel attributes of the corresponding entity class. The following snippet shows an example entity class and the corresponding static metamodel class:

```java
public class UserAccount {
  @Id
  private URI uri;

  @ParticipationConstraints(nonEmpty = true)
  @OWLDataProperty(iri = "foaf:firstName")
  String firstName;

  @ParticipationConstraints(nonEmpty = true)
  @OWLDataProperty(iri = "foaf:surname")
  String lastName;

  @ParticipationConstraints(nonEmpty = true)
  @OWLDataProperty(iri = "foaf:accountName")
  String username;

  @OWLDataProperty(iri = "ex:password")
  private String password;

  @Types
  Set<String> types;
}

@StaticMetamodel(UserAccount.class)
public abstract class UserAccount_ {

  public static volatile Identifier<UserAccount, URI> uri;
  public static volatile SingularAttribute<UserAccount, String> firstName;
  public static volatile SingularAttribute<UserAccount, String> lastName;
  public static volatile SingularAttribute<UserAccount, String> username;
  public static volatile SingularAttribute<UserAccount, String> password;
  public static volatile TypesSpecification<UserAccount, String> types;
}
```
Static metamodel is populated by the persistence unit on its startup and can be used to prevent runtime errors when referencing metamodel elements (typos in attribute names) mainly in two scenarios in JOPA:
1. Working with [descriptors](https://github.com/kbss-cvut/jopa/wiki/Descriptors)
2. Writing Criteria API queries

In both cases the static metamodel allows to reference attributes in such a way that is verified by the compiler as opposed to verification by the metamodel at runtime. See the following example:
```java
// Using dynamic metamodel, typo in attribute name leads to failures at runtime
final Descriptor descriptor = new EntityDescriptor(URI.create(StaticContexts.USER_GROUPS));
descriptor.addAttributeContext(em.getMetamodel().entity(UserGroup.class).getAttribute("members"), null);

// Using static metamodel, attribute reference is verified by the compiler
final Descriptor descriptor = new EntityDescriptor(URI.create(StaticContexts.USER_GROUPS));
descriptor.addAttributeContext(UserGroup_.members, null);
```