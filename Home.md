## Introduction
A syntax highlighting web service based on AI. Please read the [project instructions](https://seal-uzh.notion.site/Annotation-WebService-b9621a3b1b5943cba21ede82d2fcbfe3) for more details about all functionalities. 

## General Overview

The following illustration depicts the flow of the Annotation WebService.

![Architecture](./architecture.png)

After having called the `Web API` with code to be syntax highlighted, the following will be processed:
1. The code will be lexed and highlighted. This is done by the `Service Annotate` microservice. The lexed code will be returned to the `Web API` whereas the highlighted code will be stored on the Training Database.
2. The `Web API` will then forward the `tok_ids` extracted from the lexed code to the `Service Predict` microservice where the syntax highlighting is beeing predicted. The predicted syntax highlighting will be returned to the `Web API`.
3. Having received the predicted `h_code_values` the `Web API` will create a json file with the highlighted code which will be returned to the caller.

Regularily, the `Service Train` will be triggered to train the underlying prediction models. First, it will load training data from the Training Database. Then, it will train the underlying prediction models with 80% of the data and validate the improved model with the remaining 20% of the data and the validation data saved on the db. If the loss is smaller on the new model than the old one, the new model will be saved. Every time the `Service Predict` is invoked, the new best model will be loaded and used for the prediction.

## Microservices
* ### Training Service 
The training service and the prediction service are following the same structure. Both services contain a source (src) and a test folder. Furthermore, the source folders are built identically with four subfolders: _blueprints_, _models_, _repositories_, _util_.

The structure is chosen because of the official flask recommendation. Flask uses the concept of blueprints for making application components and supporting common patterns within an application. The structure is highly scalable since a Blueprint object works similarly to a Flask application object, but it is not actually an application. Rather it is a blueprint of how to construct or extend an application if needed. Even though, there is only one blueprint file called _training.py_, we have chosen this structure to easily extend the application for specific customer use cases in the future. 

The _models_ folder consists of two files: _model.py_ and _annotation.py_. The _model.py_ file contains the representation of an SHModel as a binary object, such that it can be stored on the mongo db while the _annotation.py_ file has two different classes implemented. The `AnnotationKey` class which is an object with the attribute _language_ and _lexingTokens_ and the `Annotation` class which has 7 attributes (_key_, _sourceCode_, _highlightingTokens_, _highlightingCode_, _trainedTime_, _validatedTime_ and _meta_). The `AnnotationKey` class is used to ensure that only new data is saved on the db if the combination of `language` & `lexingTokens` is unique. This is to prevent a potential overfit of the SHModel. Thus, whenever the training process is triggered the model will be trained with unique annotation objects. 

The _repositories_ folder consists again of two files: _model.py_ & _annotation.py_. Both files contain a class called `ModelRepository` respectively `AnnotationRepository`. These classes have implemented different methods to interact (e.g. fetch/modify data) with the mongo db. These methods are called from various files on different occasions (e.g. from the _training.py_ file).

The _services_ folder consists of a single file called _training.py_. This file contains the entire training process, which is responsible for the accuracy of the model in use (by the prediction service). In the following a brief overview of the training process:

The training process is built such that the _train_models_ function is initiated whenever there are enough data on the db to train. The minimum number of training data is defined via the `TRAINING_BATCH_SIZE` variable and can be modified depending on the customers needs. Consequently, whenever the number of `TRAINING_BATCH_SIZE` entries is reached for a specific language the _train_models()_ function triggers the _improve_model()_ function. This function is fetching the most recent model from the db, stores the current accuracy of the model and starts the training process via the _train()_ function. After the _train()_ function the new accuracy is computed and compared to the current one. If the new accuracy is higher, then the model will be persisted in the current repository and saved on the db. The annotation entries (training and validation set) will be updated with a timestamp. If the new accuracy is not higher than the current one, the instantiated model will be discarded. The effective training process is designed as follows:
* Set the model into fine-tune mode
* The splitted training and target set will be shuffled 
* The following variables are declared: `delta`=100, `epochs`=10, `error_convergence`=0.001
* As long as `delta` > `error_convergence` the model will be trained via the _model.finetune_on()_ function and the error is measured and compared to the error of the sample before. If the difference (delta) between the two samples is smaller/equal to 0.001 than the training process will be exited.

Lastly, the _util_ folder consists of two files: _SHModelHelper.py_ and _ShModelUtils.py_. The _SHmodelHelper.py_ handles the interaction between an SHModel and the mongo db. There are two functions which converts the SHModel into a binary file (to store on db if needed) and vice versa (for training purposes). The third function is to fetch the path of a model depending on its programming language. The _SHModelUtils.py_ file was not modified by us but needed to access certain methods which are used for the prediction- and training-service. 

* ### Code Fetcher 

* ### Prediction Service 

* ### Web API 

The repositories


## API Design and Documentation
- Why this API design? Why Swagger?

## CI/CD Pipeline
TODO

## Testing
TODO

## Demo
TODO (how to run demo)

## Authors

This project has been built by team Hack3rz:

- [Michael Ziörjen](https://github.com/miczed)
- [Sebastian Richner](https://github.com/SRichner)
- [Michael Blum](https://github.com/admi22)
- [Nicola Crimi](https://github.com/ncrimi)
- [Pascal Emmenegger](https://github.com/pemmenegger)

It is based on the following libraries:
- [UZH-ASE-AnnotationWS-FormalModel](https://github.com/MEPalma/UZH-ASE-AnnotationWS-FormalModel)
- [UZH-ASE-AnnotationWS-BaseLearner](https://github.com/MEPalma/UZH-ASE-AnnotationWS-BaseLearner)