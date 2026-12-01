# wy-checkstyle

A Checkstyle extension that provides the `UnnecessaryFullyQualifiedTypeCheck` rule.

The check reports fully qualified Java type references that can be replaced with a simple type name and an import. It leaves a qualified reference alone when another type with the same simple name is also in use and qualification is needed to avoid ambiguity.

## Compatibility

- Java 17
- Checkstyle 10.12.0
- Current release: `2.0.0`

## Java 8 compatibility

The `main` branch targets Java 17. If your project or Checkstyle runtime must use Java 8, use the dedicated [`jdk8` branch](https://github.com/jsbxyyx/wy-checkstyle/tree/jdk8), which maintains the Java 8-compatible version of this check.

Clone the repository and switch to the Java 8 branch:

```bash
git clone https://github.com/jsbxyyx/wy-checkstyle.git
cd wy-checkstyle
git switch jdk8
```

The `jdk8` branch has its own README with Java 8 build and usage instructions. Its dependency and build configuration are maintained separately from `main`.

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

Make the artifact available on the classpath used to run Checkstyle, then add the check under `TreeWalker` in your Checkstyle configuration:

```xml
<module name="TreeWalker">
    <module name="com.puppycrawl.tools.checkstyle.checks.imports.UnnecessaryFullyQualifiedTypeCheck"/>
</module>
```

The check is implemented by:

`com.puppycrawl.tools.checkstyle.checks.imports.UnnecessaryFullyQualifiedTypeCheck`

## Build

Use JDK 17 to build this branch:

```bash
./mvnw clean test
./mvnw clean package
```

The package phase produces the binary, sources, and Javadoc JARs under `target/`.

## Publish

Publishing is configured through the Sonatype Central Maven Publishing Plugin. Configure the matching server credentials in your Maven `settings.xml`, then run:

```bash
./mvnw -s "$HOME/.m2/settings.xml" clean deploy
```

On Windows Command Prompt:

```bat
mvnw.cmd -s "%USERPROFILE%\\.m2\\settings.xml" clean deploy
```

Run the deploy command only when you intend to publish a release. It requires valid Central credentials.

## License

The project metadata in [pom.xml](pom.xml) declares Apache License 2.0. Refer to individual source-file headers for their applicable notices.
