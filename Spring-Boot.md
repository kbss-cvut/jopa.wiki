## Nested JARs

If your project consists of multiple modules with JOPA entity classes being declared in a separate module from the one that contains the persistence unit declaration and setup, JOPA will not be able to discover the entity classes. This is caused by the structure of the JAR file produced by the Spring Boot Maven plugin. It contains [_nested JARs_](https://docs.spring.io/spring-boot/specification/executable-jar/nested-jars.html) which are not by default readable by the default classpath scanner implemented in JOPA.

To work around this issue, you can use the following custom Boot-aware classpath scanner:

```Java
import cz.cvut.kbss.jopa.exceptions.OWLPersistenceException;
import cz.cvut.kbss.jopa.loaders.DefaultClasspathScanner;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.boot.loader.jar.JarFile;

import java.io.File;
import java.io.IOException;
import java.util.Enumeration;
import java.util.jar.JarEntry;

/**
 * Classpath scanner supporting the Spring Boot JAR structure.
 * <p>
 * This scanner is able to detect entity classes in JAR files imported as dependencies into the application. I.e., it
 * supports nested JAR file processing.
 */
public class BootAwareClasspathScanner extends DefaultClasspathScanner {

    private static final Logger LOG = LoggerFactory.getLogger(BootAwareClasspathScanner.class);

    @Override
    protected void processJarFile(java.util.jar.JarFile jarFile) {
        LOG.trace("Scanning jar file {} for entity classes.", jarFile.getName());
        try (final JarFile localFile = new JarFile(new File(jarFile.getName()))) {
            final Enumeration<JarEntry> entries = localFile.entries();
            while (entries.hasMoreElements()) {
                final JarEntry entry = entries.nextElement();
                final String entryName = entry.getName();
                if (isJar(entryName)) {
                    processNestedJarEntries(localFile.getNestedJarFile(entry));
                } else {
                    processEntry(entryName);
                }
            }
        } catch (IOException e) {
            throw new OWLPersistenceException("Unexpected IOException reading JAR File " + jarFile, e);
        }
    }

    private void processEntry(String entryName) {
        if (entryName.endsWith(CLASS_FILE_SUFFIX) && entryName.contains(pathPattern)) {
            String className = entryName.substring(entryName.indexOf(pathPattern));
            className = className.replace('/', '.').replace('\\', '.');
            className = className.substring(0, className.length() - CLASS_FILE_SUFFIX.length());
            processClass(className);
        }
    }

    private void processNestedJarEntries(java.util.jar.JarFile jarFile) {
        LOG.trace("Scanning nested JAR file {} for entity classes.", jarFile.getName());
        final Enumeration<JarEntry> entries = jarFile.entries();
        while (entries.hasMoreElements()) {
            final String entryName = entries.nextElement().getName();
            processEntry(entryName);
        }
    }
}
```

Register it with JOPA by adding it to the properties passed to `Persistence` to create an `EntityManagerFactory`.

```Java
Map<String, String> props = new HashMap<>();
// Other configuration, such as scanned package
props.put(JOPAPersistenceProperties.CLASSPATH_SCANNER_CLASS, BootAwareClasspathScanner.class.getName());
```

If you are using Spring Boot 3.2.x and later, you need the following dependency:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-loader-classic</artifactId>
</dependency>
```
For older versions of Spring Boot, the artifactId is just `spring-boot-loader`. Also, for Spring Boot 3.2.x and later, you need to configure the Spring Boot Maven plugin to use the classic loader:

```xml
<plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
    <executions>
        <execution>
            <id>repackage</id>
            <goals>
                <goal>repackage</goal>
            </goals>
            <configuration>
                <loaderImplementation>CLASSIC</loaderImplementation>
            /configuration>
        </execution>
    </executions>
</plugin>
```

**Note:** The `BootAwareClasspathScanner` is not a part of JOPA because it would introduce a dependency on Spring Boot loader, which is something we currently do not want.