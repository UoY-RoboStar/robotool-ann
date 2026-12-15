# robotool-meta

Build from the repository root with JDK 11 and the submodules initialized.

```sh
mvn -Dtycho.version=2.7.5 -Dtycho-version=2.7.5 -B package --file pom.xml
```

After switching branches or changing submodule versions, run a clean build.
The CSP generator and textual IDE add every JAR in their respective `target/libs` directories to the build. Leftover JARs can cause Maven to report missing dependencies with names like `circus.robocalc.robochart.generator.csp-circus.robocalc.robochart.edit-2.0.0-SNAPSHOT.jar`.

```sh
mvn -Dtycho.version=2.7.5 -Dtycho-version=2.7.5 -B clean package --file pom.xml
```


