[Descriptors](https://kbss.felk.cvut.cz/jenkins/job/jopa-stable/javadoc/cz/cvut/kbss/jopa/model/descriptors/Descriptor.html) are used in JOPA to parameterize entity operations. They form a simple hierarchy of descriptors shown in the following image.

![descriptors](https://github.com/kbss-cvut/jopa/assets/2676156/b8c5b4e9-13b8-4bbe-b4ee-5240a29543f8)

- [`EntityDescriptor`](https://kbss.felk.cvut.cz/jenkins/job/jopa-stable/javadoc/cz/cvut/kbss/jopa/model/descriptors/EntityDescriptor.html) is the root describing an entity. If an entity references another entity (via object or annotation property), another `EntityDescriptor` can be used to describe the attribute
- [`ObjectPropertyCollectionDescriptor`](https://kbss.felk.cvut.cz/jenkins/job/jopa-stable/javadoc/cz/cvut/kbss/jopa/model/descriptors/ObjectPropertyCollectionDescriptor.html) is used to describe a plural object property attribute. It references an `EntityDescriptor` that is used to describe the elements
- [`FieldDescriptor`](https://kbss.felk.cvut.cz/jenkins/job/jopa-stable/javadoc/cz/cvut/kbss/jopa/model/descriptors/FieldDescriptor.html) is used to describe a literal value attribute (datatype or annotation property)

Descriptors work recursively. So unless a setting is overridden in another descriptor, the value from the root descriptor applies. Also, a descriptor can be set as an attribute descriptor of itself. This can be handy for recursive structures like *composites*.

The following sections provide details of what can be configured with descriptors.

# RDF Named Graphs (Contexts)

RDF named graphs (called *contexts* in JOPA API) allow to partition the storage into logical, uniquely identified collections of data.

Descriptors can specify the contexts (named graphs) of the relevant entity and (optionally) customize the contexts used for its attributes or referenced entities.

An `EntityDescriptor` can specify the context in which an entity is stored together with its attributes. Unless customized, all attributes of an entity are stored in the same context as the descriptor subject.

When configuring attributes, one has two options. It is possible to set just the attribute context via the `addAttributeContext` method. The descriptor will decide whether another `EntityDescriptor` or a `FieldDescriptor` will be used based on the attribute type. Object properties get a new `EntityDescriptor`, data and annotation properties get a `FieldDescriptor`. Another option is to call `addAttributeDescriptor` to specify the descriptor directly. In case of literal values, the property assertion is stored in the target context. In case of object properties, the property assertion is stored in the subject's context by default. This can be overridden by passing a `false` parameter to one of the `EntityDescriptor` constructors, which means that property assertions are stored in the target object's context.

For example, consider entities `a` and `b`.

```Java
a.hasB = b;
EntityDescriptor desc = new EntityDescriptor(URI.create("http://contextOne"));
desc.addAttributeDescriptor(hasBAttribute, new EntityDescriptor(URI.create("http://contextTwo"));
entityManager.persist(a, desc);
```
This will in effect lead to the following quads:
```
:a a :A http://contextOne .
:a :hasB :b http://contextOne .
:b a :B http://contextTwo .
```

In contrast, if we have the following code:
```Java
a.hasB = b;
EntityDescriptor desc = new EntityDescriptor(URI.create("http://contextOne"), false);
desc.addAttributeDescriptor(hasBField, new EntityDescriptor(URI.create("http://contextTwo"));
entityManager.persist(a, desc);
```
Then, the following quads will be the result:
```
:a a :A http://contextOne .
:a :hasB :b http://contextTwo .
:b a :B http://contextTwo .
```
Notice where the property assertion is stored this time - in the context of the target entity.


## Plural Contexts
It is possible to specify multiple contexts for a descriptor or any of its attributes. However, this can be used only for retrieval operations, where a union of these contexts is used to get data. This can be useful when data are stored in a set of named graphs and the application does not know concrete context for a particular entity, but it cannot use the default context to prevent data conflicts.
For write operations (persist, update), at most one context can be specified. If multiple are encountered, an `AmbiguousContextException` is thrown.