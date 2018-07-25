Introducing JOPA into a project built by Maven consists of two parts:
* Add dependencies on _jopa-impl_ and one of the OntoDriver implementations
* Use AspectJ maven plugin to process the source code

## Dependencies

The _jopa-impl_ artifact represents the core implementation of JOPA and depends the JOPA API. Add the following dependency into `pom.xml`:

```xml
<dependency>
    <groupId>cz.cvut.kbss.jopa</groupId>
    <artifactId>jopa-impl</artifactId>
</dependency>
```
Then, add one of the OntoDriver implementations:

```xml
<dependency>
    <groupId>cz.cvut.kbss.jopa</groupId>
    <artifactId>ontodriver-jena</artifactId>
    <!-- OR <artifactId>ontodriver-owlapi</artifactId> -->
    <!-- OR <artifactId>ontodriver-sesame</artifactId> -->
</dependency>
```

## AspectJ
JOPA uses AspectJ aspects to get notified of calls to entity getters and setters. The _getter aspect_ is important for lazy loading support. The _setter aspect_ allows JOPA to track transactional changes to entities. 

Prior to version **0.9.11**, there was one scenario in which AspectJ may have been skipped - if the entities did not require lazy loading (fairly common) and if changes during transactions needed not be tracked. For instance, if the application used DAOs and update implementations looked something like
```java
public void update(T entity) {
// em is EntityManager instance
em.getTransaction().begin();
em.merge(entity);
em.getTransaction.commit();
}
```
i.e., simply put, if there were no entity setter calls during a transaction, then the aspects not firing caused no harm. However, since rewriting the `BeanListenerAspect` to Java, AspectJ processing is required always, otherwise, the application will fail with `ClassCastException` when trying to cast entities to `Manageable`, defined by the aspect.

Thus, the _aspectj-maven-plugin_ needs to be included in the `build` section of `pom.xml`:

```xml
<build>
   <plugins>
      <plugin>
         <groupId>org.codehaus.mojo</groupId>
         <artifactId>aspectj-maven-plugin</artifactId>
         <configuration>
            <complianceLevel>1.8</complianceLevel>
            <source>1.8</source>
            <target>1.8</target>
            <aspectLibraries>
               <aspectLibrary>
                  <!-- This specifies where the aspects are -->
                  <groupId>cz.cvut.kbss.jopa</groupId>
                  <artifactId>jopa-impl</artifactId>
               </aspectLibrary>
            </aspectLibraries>
         </configuration>
         <dependencies>
            <dependency>
               <groupId>org.aspectj</groupId>
               <artifactId>aspectjtools</artifactId>
            </dependency>
            <dependency>
               <groupId>org.aspectj</groupId>
               <artifactId>aspectjrt</artifactId>
            </dependency>
          </dependencies>
          <executions>
             <execution>
                <phase>process-classes</phase>
                <goals>
                   <!-- use this goal to weave all your main classes -->
                   <goal>compile</goal>
                   <!-- use this goal to weave all your test classes -->
                   <goal>test-compile</goal>
                </goals>
             </execution>
          </executions>
       </plugin>
       <!-- other plugins -->
   </plugins>
</build>
```

