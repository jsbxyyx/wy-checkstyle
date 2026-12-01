# wy-checkstyle

A Checkstyle extension that provides the `UnnecessaryFullyQualifiedTypeCheck` rule.

The check reports fully qualified Java type references that can be replaced with a simple type name and an import. It leaves a qualified reference alone when another type with the same simple name is also in use and qualification is needed to avoid ambiguity.

## Compatibility

- Java 8 or later (the project is compiled with Java 8 source and target compatibility).
- Built against Checkstyle 9.3.
- Current project version: `2.0.0-jdk8`.

## What the check reports

For example, this reference can be simplified:

```java
public class Example {
    private java.util.Map<String, String> values;
}
```

to:

```java
import java.util.Map;

public class Example {
    private Map<String, String> values;
}
```

A fully qualified name is retained when another type with the same simple name is also used, because importing both types would be ambiguous.

### Limitations

- The check distinguishes package-qualified names from nested types using the Java convention that package-name components begin with lowercase letters.
- Nested type references (for example, `java.util.Map.Entry`) and fully qualified annotations are not reported.
- Wildcard imports are resolved using classes visible to the check's class loader. This works for JDK classes, but collisions from third-party or project-local wildcard imports may not be detected.

## Configure the check

Make the built artifact available on the classpath used to run Checkstyle, then add the check under `TreeWalker` in your Checkstyle configuration:

```xml
<module name="TreeWalker">
    <module name="com.puppycrawl.tools.checkstyle.checks.imports.UnnecessaryFullyQualifiedTypeCheck"/>
</module>
```

The check is implemented by:

`com.puppycrawl.tools.checkstyle.checks.imports.UnnecessaryFullyQualifiedTypeCheck`

## Build

Use JDK 8 to run Maven. In particular, the Spotless formatter used by this project relies on javac internals and may fail with newer JDKs due to Java module-access restrictions.

On macOS/Linux (or Git Bash on Windows), with the Temurin JDK 8 installation shown below:

```bash
export JAVA_HOME="$HOME/.jdks/temurin-1.8.0_442"
export PATH="$JAVA_HOME/bin:$PATH"

./mvnw -version
./mvnw clean test
./mvnw clean package -DskipTests
```

On Windows Command Prompt, set `JAVA_HOME` to your JDK 8 installation and add `%JAVA_HOME%\bin` to `PATH`, then run:

```bat
mvnw.cmd -version
mvnw.cmd clean test
mvnw.cmd clean package -DskipTests
```

The package phase produces the binary, sources, and Javadoc JARs under `target/`.

## Publish

Publishing is configured through the Sonatype Central Maven Publishing Plugin. Configure the matching server credentials in your Maven `settings.xml`, then run:

```bash
./mvnw -s "$HOME/.m2/settings.xml" clean deploy -DskipTests
```

On Windows Command Prompt:

```bat
mvnw.cmd -s "%USERPROFILE%\.m2\settings.xml" clean deploy -DskipTests
```

Run the deploy command only when you intend to publish a release. It requires valid Central credentials and should be run with JDK 8.

## License

The project metadata in [pom.xml](pom.xml) declares Apache License 2.0. Refer to individual source-file headers for their applicable notices.
