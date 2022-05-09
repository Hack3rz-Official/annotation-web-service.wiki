[![sonarcloud workflow](https://github.com/Hack3rz-Official/annotation-web-service/actions/workflows/web-api-service-dockerhub.yml/badge.svg)](https://github.com/Hack3rz-Official/annotation-web-service/actions/workflows/web-api-service-sonarcloud.yml)
[![dockerhub workflow](https://github.com/Hack3rz-Official/annotation-web-service/actions/workflows/web-api-service-dockerhub.yml/badge.svg)](https://github.com/Hack3rz-Official/annotation-web-service/actions/workflows/web-api-service-dockerhub.yml)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=web-api-service&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=web-api-service)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=web-api-service&metric=coverage)](https://sonarcloud.io/summary/new_code?id=web-api-service)

[Source Code](https://github.com/Hack3rz-Official/annotation-web-service/tree/develop/web-api)

## Description
This Web API is the central entry point of the Annotation Web Service through which each user request is processed. It communicates first with the Annotation service and consecutively with the Prediction service before it returns a styled HTML response to the client.

## Technologies

### NestJS
We decided to use the [NestJS](https://nestjs.com/) framework for this microservice. NestJs proved to be a good choice for our application thanks to its efficient, reliable and scalable properties. 

### TypeScript
To guarantee some additional coding quality and due to personal interest in the technology, we used [TypeScript](https://www.typescriptlang.org/) as our programming language.

## Folder Structure
We followed recommended practices from the NestJs documentation while developing the Web API.

## Functionality
The Web API acts as a gateway and central entry point of our service. It communicates with both the Annotation and the Prediction service. It generates a styled HTML response that can be used by the client without further modification.

## API Endpoints
For simplicity reasons we provide a Swagger OpenAPI documentation which can be seen here: xx. Switch then to Annotation Service

## Sources