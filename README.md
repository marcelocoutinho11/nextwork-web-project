# NextWork web project

Build the WAR with JDK 25 and Maven 3.6.3 or newer:

```sh
export JAVA_HOME=/path/to/jdk-25
export PATH="$JAVA_HOME/bin:$PATH"
mvn verify
```

Deploy `target/nextwork-web-project.war` to a servlet container configured to
run on Java 25. The deployment environment is not configured in this project.
