## Maven Fundamentals
- Goals: 
  - Have knowledge of how to use Maven.
  - Have knowledge of how Maven operates in a project
  - Have knowledge of how Maven builds an infrastructure for a project.
- Duration

### Qualification Criteria
- Installing Maven on your OS
- Maven Lifecycle
- Maven Plugins
- Dependency management and its working mechanism

### Maven Overview
#### Installing Maven on your OS
#### Maven Lifecycle

1. Understanding the Maven lifecycle, phases, and goals

As we start using Maven, we need to understand the Maven project lifecycle. Maven is implemented based around the concept of a `build lifecycle`. This means there is a clearly defined process to build and distribute artifacts with Maven.

What makes up a lifecycle? The stages of a lifecycle are called `phases`. In each phase, one or more `goals` can be executed.

- Build Lifecycle
  - Three built-in build lifecycles: `default`, `clean`, `site`
  - The purpose of those built-in build lifecycles
- Phases
  - The relationship between phases and a built-in build lifecycles.
  - [A Build Lifecycle is Made Up of Phases](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html#a-build-lifecycle-is-made-up-of-phases)
  - The relationship between goals and a phase

- Goals (Plugin Goals)
  - [A Build Phase is Made Up of Plugin Goals](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html#a-build-phase-is-made-up-of-plugin-goals)
  - How add execute goals?
    - call a goal via command line
    - add goals to phases (configuration in pom file)

- Quizzes!
  - Explain this command: `mvn clean dependency:copy-dependencies package`
  - In the [Default lifecycle bindings](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html#default-lifecycle-bindings-packaging-ejb-ejb3-jar-par-rar-war), what will happen when I run the command `mvn package`?
    - What will it do for my project?
    - Do the `install` and `test` phases run?
    - For the packaging type `jar`, which `plugin` and `goal` are used?
  
- Reference 
  - https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html

2. Understanding the pom file
- structure POM file
- Inheritance, Aggregation in POM 
- Quizzes!
  - What happens when you add a parent POM to the POM file?
  - What is the version of the dependency `org.springframework.cloud:spring-cloud-starter-openfeign`? Explain why `org.springframework.cloud:spring-cloud-starter-openfeign` has that version.
```
<properties>
  <spring-cloud.version>4.0.3</spring-cloud.version>
</properties>

<dependencies>
  <dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-openfeign</artifactId>
  </dependency>
</dependencies>

<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.springframework.cloud</groupId>
      <artifactId>spring-cloud-dependencies</artifactId>
      <version>${spring-cloud.version}</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```
> Your goal is to understand the structure of the POM file, the specific tasks of each tag element within it. Detailed sections related to it will be described in later parts.
- References
  - https://maven.apache.org/guides/introduction/introduction-to-the-pom.html
  - https://cguntur.me/2020/06/20/understanding-apache-maven-part-6/

### Assignment
