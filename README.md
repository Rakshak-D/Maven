# Maven starter

A small Java project that builds a JAR and runs a JUnit test. [App.java](src/main/java/com/example/App.java) prints `Hello World!` and [AppTest.java](src/test/java/com/example/AppTest.java) provides a placeholder test.

With Maven and a JDK that supports the Java 8 target, run these commands from the project root.

```sh
mvn clean package
java -cp target/demo3-1.0-SNAPSHOT.jar com.example.App
```

See [pom.xml](pom.xml) for the build configuration.
