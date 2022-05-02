[![sonarcloud workflow](https://github.com/Hack3rz-Official/annotation-web-service/actions/workflows/training-service-dockerhub.yml/badge.svg)](https://github.com/Hack3rz-Official/annotation-web-service/actions/workflows/training-service-sonarcloud.yml)
[![dockerhub workflow](https://github.com/Hack3rz-Official/annotation-web-service/actions/workflows/training-service-dockerhub.yml/badge.svg)](https://github.com/Hack3rz-Official/annotation-web-service/actions/workflows/training-service-dockerhub.yml)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=training-service&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=training-service)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=training-service&metric=coverage)](https://sonarcloud.io/summary/new_code?id=training-service)

[Source Code](https://github.com/Hack3rz-Official/annotation-web-service/tree/develop/training-service)

## Description
The Training Service has been built on top of [UZH-ASE-AnnotationWS-BaseLearner](https://github.com/MEPalma/UZH-ASE-AnnotationWS-BaseLearner). It is mainly responsible for training the Syntax Highlighting Model provided by UZH-ASE-AnnotationWS-BaseLearner. After having conducted a successful training with a Syntax Highlighting Model achieving a higher accuracy, it stores the Syntax Highlighting Model on our database where the Prediction Service can access it.

## Technologies

### Python 
Since the underlying UZH-ASE-AnnotationWS-BaseLearner is written in Python we also decided to code the Training Service in Python. Secondly, with our choice on Python we strive to benefit from Python's access to powerful AI and machine learning (ML) libraries and frameworks, and large communities.

### Flask
When it comes to web development on Python, there are two frameworks that are widely used: Django and Flask. Django is older, more mature, and a little bit more popular. On GitHub, this framework has around 28k stars, 1.5k contributors, ~170 releases, and more than 11k forks. On StackOverflow, roughly 1.2% of questions asked in a given month are related to Django. Flask, although less popular, is not far behind. On GitHub, Flask has almost 30k stars, ~445 contributors, ~21 releases, and almost 10k forks. On StackOverflow, up to 0.2% of questions asked in a given month are related to Flask.

Flask applications are known for being lightweight, mainly when compared to their Django counterparts. Flask developers call it a microframework, where micro means that the goal is to keep the core simple but extensible. It also has extensive documentation that address everything that developers need to start.

Being lightweight, easy to adopt, well-documented, and popular, we have selected Flask as our Framework for developing the Training Service's RESTful API.

### MongoDB
TODO

## Folder Structure
The Training Service repository consists of three main parts namely the root files, the src folder and the test folder. 

| Folder           |      Description      |
|------------------|-----------------------|
| src/blueprints   |  Flask uses a concept of blueprints for making application components and supporting common patterns within an application or across applications. Blueprints can greatly simplify how large applications work and provide a central means for Flask extensions to register operations on applications. | 
| src/models       |  The model files in here are NOT Syntax Highlighting Models but object-relational mappers (ORMs). They are part of the Repository Pattern and are used to bridge the conceptual gap between the world of objects and domain modeling and the world of databases and relational algebra. | 
| src/repositories | Repositories in here are classes or components that encapsulate the logic required to access data sources. They centralize common data access functionality, providing better maintainability and decoupling the infrastructure or technology used to access databases from the domain model layer. They are part of the Repository Pattern and are used as the only channel to update the database. | 
| src/services     | The core of the Training Service. In here the actual training process is orchestrated | 
| src/util         | Utility files like helper functions or files from the underlying UZH-ASE-AnnotationWS-BaseLearner | 
| test             | The folder for unit or integration tests | 

Our main motivation behind the folder structure above has been simplicity, i.e. we use a similar folder structure in all of our microservices, best practices, i.e. the repository pattern, and code extensibility, e.g. with blueprints our code stays easily adaptable or extendable.

## Training Process
TODO

The train service will be executed in an interval of 300 seconds. The service will check for each language if there is enough training data stored on the Mongo DB (batch size 100). If this is the case, the current model of each language (`python`, `java`, `kotlin`) will be fine-tuned with the database entries. If the improved model has a higher accuracy on the same test data as the current model (which is interacting with end users), then there will be a switch of the two models. The current model will be archived on the Mongo DB and the new one will be automatically used by the `service-predict` for future requests. 

WHY training batch 100?

1. Load data from database
2. If more than training data batch size, then train
3. ?train models
4. ?Compute accuracy of new model and store better model on database

## API Endpoints
For simplicity reasons we provide a Swagger OpenAPI documentation which can be seen here: xx. Switch then to Training Service


## Sources
- https://www.cosmicpython.com/book/chapter_02_repository.html
- https://docs.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/infrastructure-persistence-layer-design