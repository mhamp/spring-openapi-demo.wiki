In the Java ecosystem, JAR (Java ARchive) files are the standard packaging format for distributing libraries, frameworks, and applications. However, not all JARs are created equal. Depending on your use case—library distribution, running a microservice, or bundling dependencies—different JAR "flavors" emerge.

This article breaks down the most common types of JARs, their purposes, and how they're typically built.

---

## 1. Plain JAR (Library JAR)

**Description**:  
A plain or "vanilla" JAR contains compiled `.class` files and sometimes `META-INF` metadata, but **no external dependencies**.

**Contents**:
```swift
/com/example/MyClass.class
/META-INF/MANIFEST.MF
```
**Use Case:**
* Reusable libraries to be consumed by other applications or services.
**How To Build (Maven):
```xml
<packaging>jar</packaging>
```
***

## 2. Test JAR
### Description:
Contains only compiled test classes and resources from src/test/java and src/test/resources.

### Use Case:
Sharing test utilities or base test classes across modules.

### How to build (Maven plugin):
```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-jar-plugin</artifactId>
  <executions>
    <execution>
      <goals><goal>test-jar</goal></goals>
    </execution>
  </executions>
</plugin>
```


### How to build (Maven plugin):
```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-jar-plugin</artifactId>
  <executions>
    <execution>
      <goals><goal>test-jar</goal></goals>
    </execution>
  </executions>
</plugin>
```
## 3. Executable JAR
### Description:
Includes a `Main-Class` entry in `MANIFEST.MF`, enabling it to be executed directly with `java -jar`.


### Example MANIFEST
```css
Main-Class: com.example.MainApplication
```
### Use Case
* CLI tools
* Entry-point applications

### How to build (Maven):
```xml
<build>
  <plugins>
    <plugin>
      <artifactId>maven-jar-plugin</artifactId>
      <configuration>
        <archive>
          <manifest>
            <mainClass>com.example.MainApplication</mainClass>
          </manifest>
        </archive>
      </configuration>
    </plugin>
  </plugins>
</build>
```
***

##4. Far JAR / Uber JAR
### Description
Bundles the application’s classes plus all dependencies into one big JAR file. Common in Spring Boot or microservices.
### Use Case
* Single-deployment artifact
* Running apps in Docker, cloud, or standalone

### Tools
* `spring-boot-maven-plugin` (Spring Boot)
* `maven-shade-plugin` (generic)

### Maven Shade Plugin Example:
```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-shade-plugin</artifactId>
  <version>3.5.0</version>
  <executions>
    <execution>
      <phase>package</phase>
      <goals><goal>shade</goal></goals>
    </execution>
  </executions>
</plugin>
```
***

## 5. Multi-Module JARs
### Description
Produced in multi-module Maven projects. Each module generates its own JAR (or WAR), but they may depend on each other.
### Use Case
* Modular architecture with shared code (e.g., `core`, `api`, `service`)
***

## 6. Source JAR
### Description
Includes the original `.java` files instead of `.class` files. Helpful for IDE integration or public repositories.
### Use Case
* Published to Maven Central alongside library JARs
### Maven Shade Plugin Example:
```xml
<plugin>
  <artifactId>maven-source-plugin</artifactId>
  <executions>
    <execution>
      <goals><goal>jar</goal></goals>
    </execution>
  </executions>
</plugin>
```
***
## 7. Javadoc JAR
### Description
Bundles the generated Javadoc HTML files.
### Use Case
* Documentation hosting or Maven Central requirements
### Maven Shade Plugin Example:
```xml
<plugin>
  <artifactId>maven-javadoc-plugin</artifactId>
  <executions>
    <execution>
      <goals><goal>jar</goal></goals>
    </execution>
  </executions>
</plugin>
```
***

## Conclusion
Understanding these JAR "flavors" helps you package your Java applications more effectively depending on your deployment, testing, and distribution needs.

| JAR Type        | Contains              | Use Case                           |
|----------------|------------------------|------------------------------------|
| Plain JAR       | Compiled `.class`      | Libraries                          |
| Test JAR        | Compiled test code     | Shared testing logic               |
| Executable JAR  | Main class entry       | CLI / applications                 |
| Fat JAR         | All code + dependencies| Deployable standalone apps         |
| Source JAR      | `.java` source files   | IDE usage / repository publishing  |
| Javadoc JAR     | Javadoc HTML           | Documentation distribution         |

