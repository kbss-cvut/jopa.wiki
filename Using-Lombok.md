# JOPA with Lombok

[Lombok](https://projectlombok.org/) is a library for generating boilerplate code like getters/setters, equals/hashCode, toString, constructors and other commonly defined methods. This makes it quite useful for making object model classes more succinct. However, Lombok is an annotation processor and it has been quite problematic to get it working with AspectJ weaving required by JOPA.

Nevertheless, it is possible to get them working together (at least with Maven and in IntelliJ IDEA).


## JOPA with Lombok in Maven

