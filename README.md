# my-spring-backend
Java Spring Boot backend

# Step by step to Initialize new project
1. Create a new repository
1.1. Click New repository
1.2. Give it a name (e.g. my-spring-backend)
1.3. Choose Public or Private
1.4 Initialize with a README (optional)

2. Open the repository in Codespaces
2.1. Click Code
2.2. Select the Codespaces tab
2.3 Click Create codespace on main

3. Verify Java is installed (On Codespaces)
command to terminal bash:
- java -version
- mvn -version

4. Generate a Spring Boot project: Run bash

curl https://start.spring.io/starter.tgz \
  -d dependencies=web \
  -d type=maven-project \
  -d language=java \
  -d bootVersion=3.5.3 \
  -d javaVersion=21 \
  -d groupId=com.example \
  -d artifactId=demo \
  -d name=demo \
| tar -xzvf -

5. Run the application
command to terminal bash:
- chmod +x mvnw
- ./mvnw spring-boot:run

➡You should see: Started DemoApplication
The application runs on: http://localhost:8080 (if local)
