[![sonarcloud workflow](https://github.com/Hack3rz-Official/annotation-web-service/actions/workflows/annotation-service-dockerhub.yml/badge.svg)](https://github.com/Hack3rz-Official/annotation-web-service/actions/workflows/annotation-service-sonarcloud.yml)
[![dockerhub workflow](https://github.com/Hack3rz-Official/annotation-web-service/actions/workflows/annotation-service-sonarcloud.yml/badge.svg)](https://github.com/Hack3rz-Official/annotation-web-service/actions/workflows/annotation-service-dockerhub.yml)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=annotation-service&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=annotation-service)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=annotation-service&metric=coverage)](https://sonarcloud.io/summary/new_code?id=annotation-service)

[Source Code for Annotation Service](https://github.com/Hack3rz-Official/annotation-web-service/tree/develop/annotation-service)

## Description
The Annotation Service is responsible for the lexing of the code (i.e., it turns the code into a sequence of lexing tokens with an assigned meaning). Furthermore, the service is responsible for persisting the code in the database so the training service can use it. In addition to the lexing tokens, the annotation service also produces highlighting tokens that are persisted in the database. These highlighting tokens can be considered the "labels" of the data, that will be used to train the underlying deep learning model in the training service. The service delegates the lexing and highlighting to a library that was provided to us: [UZH-ASE-AnnotationWS-FormalModel](https://github.com/MEPalma/UZH-ASE-AnnotationWS-FormalModel). 


## Technologies
The following sections describe the technologies used in the Annotation Service and reasons for their usage.

### Java 
Since the underlying UZH-ASE-AnnotationWS-FormalModel is written in Java we decided to use the same language for the service that wraps it. The service uses Java version 11 since it is the first long-term support (LTS) release after Java 8 for which the support was stopped in 2019. Furthermore, there are numerous Open JDK release for this version of Java which gives us more flexibility when running the code within Docker containers. 

### Gradle
To automate the build and test process and to manage the dependencies we used [Gradle](https://gradle.org/). This choice was motivated by our team's preference for the simple syntax in which to define the build and test tasks in comparison to the XML syntax of Maven. Additionally, our team had more experience with the Gradle Plugin eco-system which facilitated the integration of the code quality checks (i.e., Sonarqube). 

### Spring Boot
We used the widely popular [SpringBoot](https://spring.io/projects/spring-boot) Framework to build the web service and its corresponding REST API. This choice was mainly motivated due to prior knowledge of and experience with the framework within our team. Furthermore, due to its popularity a lot of educational resources are available which facilitated the development of the service. The framework is built around the popular Model-View-Controller pattern. This is also reflected in the folder structure explained below.

### MongoDB
The service connects to the same MongoDB instance that both the prediction and the training service connect to. Further information on the database and our motivation for picking MongoDB can be found in the [Database Wiki](https://github.com/Hack3rz-Official/annotation-web-service/wiki/Database#mongodb).

### Lombok
To facilitate the development and to increase the readability of the Java code we made use of [Lombok](https://projectlombok.org/). Lombok uses Annotations to generate a wide-range of boilerplate code (e.g., getters, setters, builder pattern, making classes immutable, etc.). It is often used in combination with the SpringBoot Framework which also relies heavily on Java Annotations. 

## Folder Structure
The annotation service uses the default folder structure suggested by the SpringBoot framework. It is described below:

| Folder           |      Description      |
|------------------|-----------------------|
|`gradle`          | Contains the gradle wrapper so the project can be used without installing gradle first |
|`libs`            | Contains all external libraries used. Currently, only the [SHOracle.jar](https://github.com/MEPalma/UZH-ASE-AnnotationWS-FormalModel/blob/main/Library/SHOracle.jar) library is used. All `.jar` files in this folder will automatically be added as dependencies by gradle. |
|`src/main/java/.../controller`| Contains the controller that is responsible for mapping the REST endpoints to the functionality provided by the services. |
|`src/main/java/.../dto`| Contains the Data Transfer Objects (DTOs) that were used as input for the REST API. |
|`src/main/java/.../enumeration`| Contains all custom enumerations used the application.|
|`src/main/java/.../exception` | Contains all custom exceptions used the application. |
|`src/main/java/.../model` | Contains the models in the MVC pattern. |
|`src/main/java/.../repository` | Contains all the repositories used the application. They are responsible for accessing the database and provide useful abstractions for CRUD operations. |
|`src/main/java/.../service`| Contains all the services used within the application. The SpringBoot guidelines recommend to expose reusable logic in Services and to keep Controllers as slim as possible. |
|`src/main/resources/`| Contains additional resources such as a property file that can be used to configure the application. |
|`src/test/java/` | Contains all the tests for the application. |

For readability purposes the package name `com.hack3rz.annotationservice` was replaced by `...` in the table above.

## Annotation Process
The annotation service exposes a single endpoint which can be used to submit code to the service. In addition to the source code, the language needs to be specified. The [`AnnotationController`](https://github.com/Hack3rz-Official/annotation-web-service/blob/develop/annotation-service/src/main/java/com/hack3rz/annotationservice/controller/AnnotationController.java) will handle the request and orchestrate the behaviour of the application. In a first step, the lexing of the code is delegated to the [`AnnotationService`](https://github.com/Hack3rz-Official/annotation-web-service/blob/develop/annotation-service/src/main/java/com/hack3rz/annotationservice/service/AnnotationService.java). This service will instantiate the correct lexer provided by the `SHOracle.jar` library and delegate the lexing to it. In a second step, the controller delegates the persisting of the code to the database to the same [`AnnotationService`](https://github.com/Hack3rz-Official/annotation-web-service/blob/develop/annotation-service/src/main/java/com/hack3rz/annotationservice/service/AnnotationService.java). The service will make use of the [`AnnotationRepository`](https://github.com/Hack3rz-Official/annotation-web-service/blob/develop/annotation-service/src/main/java/com/hack3rz/annotationservice/repository/AnnotationRepository.java) to save the annotation to the database. Additionally, it will instantiate a highlighter for the code and store the highlighting tokens as well. The persisting is executed asynchronously so the API can already return the lexing tokens to the client and handle the persisting in a non-blocking way.

## Dockerization
The service was containerized using a [`Dockerfile`](https://github.com/Hack3rz-Official/annotation-web-service/blob/develop/annotation-service/Dockerfile). The file makes use of a multi-stage build process that caches the gradle dependencies to speed up subsequent builds. All the base images used in the Dockerfile have been carefully selected to ensure that the build works on most machines (including new M1 MacBooks). 

## API Endpoints
For simplicity reasons we provide a Swagger OpenAPI documentation which can be accessed here: http://localhost:8082/. Make sure to select "annotation-service" in the top right dropdown. The specification for this service can be found in the [`openapi.json`](https://github.com/Hack3rz-Official/annotation-web-service/blob/develop/annotation-service/openapi.json) file. 

```
curl -X 'POST' \
  'http://localhost:4000/api/v1/annotation' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{
  "language": "JAVA",
  "code": "public class Test { public void test() { System.out.println(\"Hello World\"); } }"
}'
```

## Sources
- [New Features in Java 11, Baledung.com, July 9, 2021](https://www.baeldung.com/java-11-new-features)