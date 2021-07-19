This page contains frequently encountered issues/problems and their solutions.

###### 1. I am getting a `java.lang.NoSuchMethodException: cz.cvut.kbss.termit.aspect.ChangeTrackingAspect.aspectOf()` or `java.lang.ClassCastException: X cannot be cast to cz.cvut.kbss.jopa.model.BeanListenerAspect$Manageable`

This means that the code has not been correctly processed by the AspectJ compiler. JOPA uses [AspectJ](https://www.eclipse.org/aspectj/) aspects to realize some of its critical functionality (change tracking, for instance). Usually, the easiest way to achieve this is by using the `aspectj-maven-plugin`, which processes the built byte-code and enhances it with the aspect-related instructions. However, often when running a JOPA-based application from an IDE, it can happen that the IDE will use just the Javac compiler to build the source code and then run the application, leading to the aforementioned exceptions.

The first exception usually occurs in connection with Spring.

**Solution:** A solution to this problem is rebuilding the project again and ensuring AspectJ has been used to process the code (e.g., via the Maven plugin). In IntelliJ IDEA, it is also possible to set the AspectJ compiler (`ajc`) as the Java compiler IDEA will use.