[![sonarcloud workflow](https://github.com/Hack3rz-Official/annotation-web-service/actions/workflows/prediction-service-dockerhub.yml/badge.svg)](https://github.com/Hack3rz-Official/annotation-web-service/actions/workflows/prediction-service-sonarcloud.yml)
[![dockerhub workflow](https://github.com/Hack3rz-Official/annotation-web-service/actions/workflows/prediction-service-sonarcloud.yml/badge.svg)](https://github.com/Hack3rz-Official/annotation-web-service/actions/workflows/prediction-service-dockerhub.yml)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=prediction-service&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=prediction-service)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=prediction-service&metric=coverage)](https://sonarcloud.io/summary/new_code?id=prediction-service)

[Source Code for Prediction Service](https://github.com/Hack3rz-Official/annotation-web-service/tree/develop/prediction-service)

## Description
The Prediction Service consists of two main files. The `app.py` file and the `tests.py` file. The service is embedded in the flask web frame work such as the other services in this project. Furthermore, it is containerised as an individual docker file. 

The `app.py` respectively the function predict() checks for a request body (in .json format) and extracts the two variables `lang_name` and `tok_ids`. `lang_name` stores the name of the programming language as a string, whereas the array `tok_ids` stores all the token id's. These tokens were returned by the lexing function lying on the Annotation Service. The return value of the `predict()` is an array of `h_code_values`. These are the predicted classification of the SHModel and are responsible for the final colour of the returned source code to the end user. A model must be trained before the prediction function is called by an end-user. A newly invoked model, which has not been trained does not return anything meaningful. 


## Technologies
The following sections describe the technologies used in the Prediction Service and reasons for their usage.

### Python 
Since the underlying UZH-ASE-AnnotationWS-BaseLearner is written in Python we also decided to code the Training Service in Python. Secondly, with our choice on Python we strive to benefit from Python's access to powerful AI and machine learning (ML) libraries and frameworks, and large communities.

### Flask
When it comes to web development on Python, there are two frameworks that are widely used: Django and Flask. Django is older, more mature, and a little bit more popular. On GitHub, this framework has around 28k stars, 1.5k contributors, ~170 releases, and more than 11k forks. On StackOverflow, roughly 1.2% of questions asked in a given month are related to Django. Flask, although less popular, is not far behind. On GitHub, Flask has almost 30k stars, ~445 contributors, ~21 releases, and almost 10k forks. On StackOverflow, up to 0.2% of questions asked in a given month are related to Flask.

Flask applications are known for being lightweight, mainly when compared to their Django counterparts. Flask developers call it a microframework, where micro means that the goal is to keep the core simple but extensible. It also has extensive documentation that address everything that developers need to start.

Being lightweight, easy to adopt, well-documented, and popular, we have selected Flask as our Framework for developing the Training Service's RESTful API.

### MongoEngine
Being able to interact with the MongoDB, MongoEngine is used. MongoEngine is a Python library that acts as an Object Document Mapper. It was first released in 2015 as an open-source project and is built on top of PyMongo (official Python driver by MongoDB). MongoEngine allows to define a schema via classes for your document data. It will then map the documents into those classes and allows for any kind of manipulation. To interact with clearly defined objects documents convinced the team of MongoEngine over PyMongo (which returns mainly dictionaries).

The team decided on using MongoEngine because it seemed to be the most popular and easy to use library for MongoDB interactions in Python. Plus, it is easy to learn as well as easy to use and facilitated the development of the Prediction Service.

## Folder Structure
The Training Service and Prediction Service are following the same structure. Both services contain a source (src) and a test folder:

| Folder           |      Description      |
|------------------|-----------------------|
| src/controller   |  A controller is responsible for responding to requests made against an API endpoint. Currently, we only have the prediction controller which handle the `api/v1/prediction` request. | 
| src/models       |  The model files in here are NOT Syntax Highlighting Models but object-relational mappers (ORMs). They are part of the Repository Pattern and are used to bridge the conceptual gap between the world of objects and domain modeling and the world of databases and relational algebra. | 
| src/repositories | Repositories in here are classes or components that encapsulate the logic required to access data sources. They centralize common data access functionality, providing better maintainability and decoupling the infrastructure or technology used to access databases from the domain model layer. They are part of the Repository Pattern and are used as the only channel to update the database. | 
| src/services     | The core of the Prediction Service. In here the actual training process is orchestrated | 
| src/util         | Utility files like helper functions or files from the underlying UZH-ASE-AnnotationWS-BaseLearner | 
| test             | The folder for unit or integration tests | 
| app.py           | The entrypoint of the Flask application | 
| config.py           | Config properties for local testing | 

Our main motivation behind the folder structure above has been simplicity, i.e. we use a similar folder structure in all of our microservices, best practices, i.e. the repository pattern, and code extensibility, e.g. with the repository pattern our code stays easily adaptable or extendable.

## Prediction Process
The Prediction Service is a wrapper around the underlying UZH-ASE-AnnotationWS-BaseLearner and only aggregates incoming data and passes it on to the prediction function placed on the provided `SHModel` object. Thus, the actual prediction process could be outsourced.

## API Endpoints
The Prediction Service only has the following endpoint which one can predict the `h_code_value` classification of a given source code.

```
curl -X 'POST' \
  'http://localhost:4000/api/v1/prediction' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{
  "lang_name": "java",
  "tok_ids": [
    1,
    2,
    3,
    4,
    5,
    6,
    7,
    8,
    9,
    10
  ]
}'
```

Options for *lang_name* are `java`, `python3` or `kotlin`.

For more documentation visit Swagger UI at http://localhost:8082