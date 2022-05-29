[![sonarcloud workflow](https://github.com/Hack3rz-Official/annotation-web-service/actions/workflows/web-api-service-dockerhub.yml/badge.svg)](https://github.com/Hack3rz-Official/annotation-web-service/actions/workflows/web-api-service-sonarcloud.yml)
[![dockerhub workflow](https://github.com/Hack3rz-Official/annotation-web-service/actions/workflows/web-api-service-sonarcloud.yml/badge.svg)](https://github.com/Hack3rz-Official/annotation-web-service/actions/workflows/web-api-service-dockerhub.yml)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=web-api-service&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=web-api-service)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=web-api-service&metric=coverage)](https://sonarcloud.io/summary/new_code?id=web-api-service)

[Source Code for Web API](https://github.com/Hack3rz-Official/annotation-web-service/tree/develop/web-api)

## Description
The Web API service acts as a gateway and is the central entry point of the Annotation Web Service through which each user request is processed.
It communicates first with the [Annotation Service](./Annotation-Service) and consecutively with the [Prediction Service](./Prediction-Service) before it returns a styled HTML response to the client.

It accepts a JSON object with a `code` property containing the request's code to be highlighted and the code's `language`
(a more detailed description of the API can be found under [API Endpoints](./Web-API.md#API-Endpoints)).

The request object is processed and then passed on the [Annotation Service](./Annotation-Service), which returns an array of lexing token objects.
These are then mapped to an array `tok_ids` which are then used to make another call to the [Prediction Service](./Prediction-Service), together with the `language` to get the highlight code values back.
Finally, these codes are then used to build styled HTML, representing the highlighted code. The final result also contains the css definitions to style the code according to the predicted values.
The resulting HTML is then returned to the client, which is ready to be displayed in a browser, without further modifications.

## Technologies

### NestJS
We decided to use the open source [NestJS](https://nestjs.com/) framework for the gateway to provide the client/customer-facing API.

Nest is a production-ready Node framework which allows to build robust and scalable server-side applications and microservices.
It offers a wide range of features and is very adaptable in regard to technologies used in combination with Nest.
Therefore, it proved to be a good choice for our application and allowed us to build an efficient layer between our microservices and client-facing API.
It would also allow us to build more advanced features in the future (e.g., easily add more databases, websockets, queues, etc.), as our stakeholder's requirements change and grow in the future. 

### TypeScript
To ensure type safety, improve code quality, and due to personal interest in the technology, we used [TypeScript](https://www.typescriptlang.org/) as our programming language.
This is also fully supported by the Nest framework and allows us to maintain a high code standard now and in the future.

## Folder Structure
We followed recommended practices from the NestJs documentation while developing the Web API.
The folder structure is as follows.

| Folder               | Description                                                                                                                                                                                               |
|----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| src/config           | The folder containing the project's configuration file. This can be used throughout the project and across the different services and modules.                                                            | 
| src/constants        | This folder contains all constants that are shared across the application. For example, the supported languages are stored in an enum and can be reused.                                                  | 
| src/html-generator   | The HtmlGenerator service together with its tests is located in this folder.                                                                                                                              | 
| src/modules          | The Highlight module and its corresponding service, controller and dtos are stored in a subfolder of this folder. In the future, larger parts (modules) of the application would also be stored in here.  | 
| src/main.ts          | Main file of the application, which contains the application's configuration and startup/bootstrap logic.                                                                                                 | 
| *.spec.ts            | As recommended by the guide, the test files belonging to the services are located close to the class to be tested. Therefore, most tests are located in the src folder, close to their counterparts.      | 
| test/mock            | The folder containing mock data for the tests                                                                                                                                                             | 

## API Endpoints
For simplicity reasons we provide a Swagger OpenAPI documentation which can be accessed here: http://localhost:8082/. Make sure to select "Web API" in the top right dropdown. The specification for this service can be found in the [`openapi.json`](https://github.com/Hack3rz-Official/annotation-web-service/blob/develop/web-api/openapi.json) file. 
The Web API only has the following endpoint which one can request syntax highlighted code.

```
curl -X 'POST' \
  'http://localhost:8081/api/v1/highlight' \
  -H 'accept: */*' \
  -H 'Content-Type: application/json' \
  -d '{
  "language": "java",
  "code": "public class Test { public void test() { System.out.println(\"Hello World\"); } }"
}'
```

For more documentation visit Swagger UI at http://localhost:8082

## Sources
- https://nestjs.com
- https://github.com/Hack3rz-Official/annotation-web-service/tree/develop/web-api