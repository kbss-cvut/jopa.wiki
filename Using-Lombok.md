# JOPA with Lombok

[Lombok](https://projectlombok.org/) is a library for generating boilerplate code like getters/setters, equals/hashCode, toString, constructors and other commonly defined methods. This makes it quite useful for making object model classes more succinct. However, Lombok is an annotation processor and it has been quite problematic to get it working with AspectJ weaving required by JOPA.

Nevertheless, it is possible to get them working together (at least with Maven and in IntelliJ IDEA).


## Lombok + AspectJ in Maven

Besides the usual Lombok dependency, the AspectJ maven plugin (or its alternatives supporting Java 9 and later) needs to be configured to handle the Lomboked source files. The following POM snippet shows configuration of the AspectJ maven plugin based on [this](https://github.com/rzwitserloot/lombok/issues/995#issuecomment-421081283) comment on the corresponding Lombok issue.

```xml
<plugin>
    <groupId>com.nickwongdev</groupId>
    <artifactId>aspectj-maven-plugin</artifactId>
    <version>1.12.6</version>
    <configuration>
        <complianceLevel>${jdk.version}</complianceLevel>
        <source>${jdk.version}</source>
        <target>${jdk.version}</target>
        <!-- These are added for integration with Lombok -->
        <forceAjcCompile>true</forceAjcCompile>
        <sources/>
        <weaveDirectories>
            <weaveDirectory>${project.build.directory}/classes</weaveDirectory>
        </weaveDirectories>
        <!-- These were added for integration with Lombok -->
        <aspectLibraries>
            <aspectLibrary>
                <groupId>cz.cvut.kbss.jopa</groupId>
                <artifactId>jopa-impl</artifactId>
            </aspectLibrary>
        </aspectLibraries>
    </configuration>
    <dependencies>
        <dependency>
            <groupId>org.aspectj</groupId>
            <artifactId>aspectjtools</artifactId>
            <version>${aspectj.version}</version>
        </dependency>
        <dependency>
            <groupId>org.aspectj</groupId>
            <artifactId>aspectjrt</artifactId>
            <version>${aspectj.version}</version>
        </dependency>
    </dependencies>
    <executions>
        <execution>
            <phase>process-classes</phase>
            <goals>
                <goal>compile</goal>
                <goal>test-compile</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```
The compiler plugin should also be configured to run the Lombok annotation processor. With this configuration, entity classes processed by Lombok are then weaved by AspectJ compiler. Full setup can be found in the [Example04](https://github.com/kbss-cvut/jopa-examples/tree/master/example04-jopa-spring) `pom.xml` in the JOPA examples [repository](https://github.com/kbss-cvut/jopa-examples).

## Lombok + AspectJ in IntelliJ IDEA

Using Lombok and AspectJ in Maven is all good, but what one usually wants is being able to run code (or tests) from the IDE. IntelliJ IDEA supports both Lombok and AspectJ, to make them work both together it is necessary to:
1. Enable annotation processing (to let Lombok process the source code)
2. Use Ajc as the Java compiler
3. **IMPORTANT:** Enable `Post-compile weave mode` on [module level](https://www.jetbrains.com/help/idea/using-the-aspectj-ajc-compiler.html#redefine_aspectpath_in_facet). Note that as per the documentation, your project should not contain `.aj` files. For JOPA, this is no problem, since its aspects are written as Java classes.

