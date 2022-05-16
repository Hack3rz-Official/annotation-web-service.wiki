[![sonarcloud workflow](https://github.com/Hack3rz-Official/annotation-web-service/actions/workflows/training-service-dockerhub.yml/badge.svg)](https://github.com/Hack3rz-Official/annotation-web-service/actions/workflows/training-service-sonarcloud.yml)
[![dockerhub workflow](https://github.com/Hack3rz-Official/annotation-web-service/actions/workflows/training-service-dockerhub.yml/badge.svg)](https://github.com/Hack3rz-Official/annotation-web-service/actions/workflows/training-service-dockerhub.yml)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=training-service&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=training-service)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=training-service&metric=coverage)](https://sonarcloud.io/summary/new_code?id=training-service)

[Source Code for Training Service](https://github.com/Hack3rz-Official/annotation-web-service/tree/develop/training-service)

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
The Training Service and the Prediction Service are following the same structure. Both services contain a source (src) and a test folder:

| Folder           |      Description      |
|------------------|-----------------------|
| src/controller   |  A controller is responsible for responding to requests made against an API endpoint. Currently, we only have the training controller which handle the `api/v1/training` request. | 
| src/model       |  The model files in here are NOT Syntax Highlighting Models but object-relational mappers (ORMs). They are part of the Repository Pattern and are used to bridge the conceptual gap between the world of objects and domain modeling and the world of databases and relational algebra. The _models_ folder consists of two files: _model.py_ and _annotation.py_. The _model.py_ file contains the representation of an SHModel as a binary object, such that it can be stored on the mongo db while the _annotation.py_ file has two different classes implemented. The `AnnotationKey` class which is an object with the attribute _language_ and _lexingTokens_ and the `Annotation` class which has 7 attributes (_key_, _sourceCode_, _highlightingTokens_, _highlightingCode_, _trainedTime_, _validatedTime_ and _meta_). The `AnnotationKey` class is used to ensure that only new data is saved on the db if the combination of `language` & `lexingTokens` is unique. This is to prevent a potential overfit of the SHModel. Thus, whenever the training process is triggered the model will be trained with unique annotation objects.  | 
| src/repository | Repositories in here are classes or components that encapsulate the logic required to access data sources. They centralize common data access functionality, providing better maintainability and decoupling the infrastructure or technology used to access databases from the domain model layer. They are part of the Repository Pattern and are used as the only channel to update the database. The _repositories_ folder consists again of two files: _model.py_ & _annotation.py_. Both files contain a class called `ModelRepository` respectively `AnnotationRepository`. These classes have implemented different methods to interact (e.g. fetch/modify data) with the mongo db. These methods are called from various files on different occasions (e.g. from the _training.py_ file). | 
| src/service     | The core of the Training Service. In here the actual training process is orchestrated | 
| src/util         | Utility files with helper functions or files from the underlying UZH-ASE-AnnotationWS-BaseLearner. The `SHModelHelper.py` helps to convert the `SHModel` object into a binary file which will be stored on the database and vice versa. The `SHModelUtils.py` file has been copied from the UZH-ASE-AnnotationWS-BaseLearner and is mainly used to load `SHModel` objects from a directory and persist it to the directory. | 
| test         | The folder for unit and integration tests | 
| app.py           | The entrypoint of the Flask application | 
| config.py           | Config properties for local testing | 

Our main motivation behind the folder structure above has been simplicity, i.e. we use a similar folder structure in all of our microservices, best practices, i.e. the repository pattern, and code extensibility, e.g. with the repository pattern our code stays easily adaptable or extendable.

## Training Process
The training process is built such that the _train_models_ function is initiated whenever there are enough data on the db to train. The minimum number of training data is defined via the `TRAINING_BATCH_SIZE` variable and can be modified depending on the customers needs. Consequently, whenever the number of `TRAINING_BATCH_SIZE` entries is reached for a specific language the _train_models()_ function triggers the _improve_model()_ function. This function is fetching the most recent model from the db, stores the current accuracy of the model and starts the training process via the _train()_ function. After the _train()_ function the new accuracy is computed and compared to the current one. If the new accuracy is higher, then the model will be persisted in the current repository and saved on the db. The annotation entries (training and validation set) will be updated with a timestamp. If the new accuracy is not higher than the current one, the instantiated model will be discarded. The effective training process is designed as follows:
* Set the model into fine-tune mode
* The splitted training and target set will be shuffled 
* The following variables are declared: `delta`=100, `epochs`=10, `error_convergence`=0.001
* As long as `delta` > `error_convergence` the model will be trained via the _model.finetune_on()_ function and the error is measured and compared to the error of the sample before. If the difference (delta) between the two samples is smaller/equal to 0.001 than the training process will be exited.

WHY TRAINING_BATCH_SIZE 100?
WHY LAST THREE COMPARED TO CURRENT?

## API Endpoints
The Training Service only has the following endpoint which one can trigger the Training Flow manually:

```
curl -X 'PUT' \
  'http://localhost:8085/api/v1/training' \
  -H 'accept: */*' \
  -H 'Content-Type: application/json' \
  -d '{
  "model": "all"
}'
```

Options for *model* are `all`, `java`, `python3` or `kotlin`.

For more documentation visit Swagger UI at http://localhost:8082

## Sources
- https://www.cosmicpython.com/book/chapter_02_repository.html
- https://docs.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/infrastructure-persistence-layer-design