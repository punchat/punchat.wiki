# To Create new microservice follow next steps:
## 1. Create child maven module in services folder
## 2. Set parent
```xml
<parent>
    <groupId>com.github.punchat</groupId>
    <artifactId>ms-parent</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <relativePath>../ms-parent/pom.xml</relativePath>
</parent>
```
## 3. Add build section with plugins
```xml
<build>
    <finalName>!NAME!</finalName>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
        </plugin>
        <plugin>
            <groupId>com.spotify</groupId>
            <artifactId>dockerfile-maven-plugin</artifactId>
        </plugin>
    </plugins>
</build>
```
## 4. Probably you will need following dependencies:
### To automatically connect to discovery and config server add:
```xml
<dependency>
    <groupId>com.github.punchat</groupId>
    <artifactId>punchat-ms-starter</artifactId>
    <version>${punchat.ms.version}</version>
</dependency>
```
### To add some web features such as validation errors (and swagger soon) handling add:
```xml
<dependency>
    <groupId>com.github.punchat</groupId>
    <artifactId>punchat-web-starter</artifactId>
    <version>${punchat.ms.version}</version>
</dependency>
```
### To get authentication and authorization features such as AuthContext add:
```xml
<dependency>
    <groupId>com.github.punchat</groupId>
    <artifactId>punchat-uaa-client-starter</artifactId>
    <version>${punchat.ms.version}</version>
</dependency>
```
## 5. Add Dockerfile
```Dockerfile
FROM openjdk:8-jre-alpine

ARG JAR_FILE
ADD ${JAR_FILE} app.jar

ENTRYPOINT ["/usr/bin/java", "-Dspring.profiles.active=registration-first", "-Djava.security.egd=file:/dev/./urandom", "-Xmx200m", "-jar", "app.jar"]
```
## 6. Add corresponding lines into docker-compose.yml
```yml
!NAME!:
    image: punchat/!NAME!
    container_name: punchat_!NAME!
    restart: always
    environment:
      PORT: ${!NAME!_PORT}
    expose:
      - "${!NAME!_PORT}"
    ports:
      - 8678:${!NAME!_PORT}
```
## 7. Add enviroment variable into .env file
```
!NAME!_PORT=!PORT!
```
## 8. Put required props into application.yml
```yml
spring:
  application:
    name: ${appName:!NAME!}
```
## 9. Don't forget to update uaa service config (config repo). You should add following lines to let uaa know about your microservice credentials. And after that you should restart uaa.
```yml
uaa:
  clients:
    ...
    -
      client-id: ${!NAME!_SERVICE_CLIENT_ID:id}
      client-secret: ${!NAME!_SERVICE_CLIENT_SECRET:pass}
      scopes:
        - server
      grant-types:
        - client_credentials
```
## 10. Update configurations (config repo) - create yml config file with name of your spring application
## 11. Make sure that all tests are green and build is success (see "How to test" wiki docs)
## 12. Write nomad job specification
## 13. Allow health checks