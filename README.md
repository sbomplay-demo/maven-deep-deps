# Maven Deep Dependencies Demo

## Purpose
Demonstrates Maven packages with extremely deep dependency trees for SBOM analysis testing.

## What It Demonstrates
- **Deep dependency chains**: 10-15+ levels of transitive dependencies
- **Complex Java ecosystem**: Spring Boot, Hibernate, messaging systems, web frameworks
- **Maven ecosystem**: How Java packages create extensive dependency graphs with group IDs

## Packages Included

### spring-boot-starter-web (3.2.0)
- **Depth**: 12-15+ levels
- **Why deep**: Web framework with embedded Tomcat, Spring MVC, JSON processing, logging
- **Example chain**: spring-boot-starter-web → spring-webmvc → spring-beans → spring-core

### spring-boot-starter-data-jpa (3.2.0)
- **Depth**: 12-15+ levels
- **Why deep**: Database abstraction with Hibernate, connection pooling, transaction management
- **Example chain**: spring-boot-starter-data-jpa → hibernate-core → byte-buddy → ASM

### spring-boot-starter-security (3.2.0)
- **Depth**: 10-12 levels
- **Why deep**: Security framework with authentication, authorization, cryptography
- **Example chain**: spring-boot-starter-security → spring-security-web → spring-web

### kafka-clients (3.6.1)
- **Depth**: 10-12 levels
- **Why deep**: Distributed messaging with compression, metrics, serialization
- **Example chain**: kafka-clients → lz4-java → snappy-java → compression libraries

### jackson-databind (2.16.0)
- **Depth**: 8-10 levels
- **Why deep**: JSON processing with annotations, data type handling
- **Example chain**: jackson-databind → jackson-core → jackson-annotations

### hibernate-core (6.4.0.Final)
- **Depth**: 12-15+ levels
- **Why deep**: ORM framework with bytecode manipulation, JDBC, caching
- **Example chain**: hibernate-core → jandex → classmate → byte-buddy → ASM

## Expected SBOM Characteristics
- **Total dependencies**: 80-150+ packages (direct + transitive)
- **Dependency depth**: Maximum 12-15 levels
- **Ecosystems detected**: Maven
- **License variety**: Mix of Apache-2.0, EPL, LGPL, MIT
- **Group IDs**: org.springframework, org.hibernate, com.fasterxml, org.apache

## Maven Dependency Format
Maven uses group:artifact:version format:
- Group ID: Organization/project identifier (e.g., org.springframework.boot)
- Artifact ID: Specific module name (e.g., spring-boot-starter-web)
- Version: Semantic version (e.g., 3.2.0)

## Usage with GitHub Dependency Graph
1. Push this repository to GitHub
2. Enable Dependency Graph in repository settings (Settings → Security & analysis)
3. GitHub will automatically parse `pom.xml`
4. Analyze with SBOM Play to see the full dependency tree

## Testing Notes
- Maven dependency trees are well-structured with clear group/artifact identifiers
- Spring Boot dependencies are particularly deep due to the framework's modular design
- GitHub Dependency Graph may take a few minutes to process
- Transitive dependencies are automatically resolved by Maven
- Some dependencies may have optional scopes that won't be included

