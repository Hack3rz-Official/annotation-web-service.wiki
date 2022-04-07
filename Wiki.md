<h1 align="center">
  Annotation WebService
  <br>
</h1>
<p align="center">
</p>

### Introduction
A syntax highlighting web service based on AI. Please read the [project instructions](https://seal-uzh.notion.site/Annotation-WebService-b9621a3b1b5943cba21ede82d2fcbfe3) for more details about all functionalities. 

### General Overview

The following illustration depicts the flow of the Annotation WebService.

![Architecture](./architecture.png)

After having called the `Web API` with code to be syntax highlighted, the following will be processed:
1. The code will be lexed and highlighted. This is done by the `Service Annotate` microservice. The lexed code will be returned to the `Web API` whereas the highlighted code will be stored on the Training Database.
2. The `Web API` will then forward the `tok_ids` extracted from the lexed code to the `Service Predict` microservice where the syntax highlighting is beeing predicted. The predicted syntax highlighting will be returned to the `Web API`.
3. Having received the predicted `h_code_values` the `Web API` will create a json file with the highlighted code which will be returned to the caller.

Regularily, the `Service Train` will be triggered to train the underlying prediction models. First, it will load training data from the Training Database. Then, it will train the underlying prediction models with 80% of the data and validate the improved model with the remaining 20% of the data. If the loss is smaller on the new model than the old one, the new model will be saved. Every time the `Service Predict` is invoked, the new best model will be loaded and used for the prediction.

## annotation-services
...
## service-train
The train service is responsible for training & switching models. The train service will be executed in an interval of 300 seconds. The service will check for each language if there is enough training data stored on the Mongo DB (batch size 100). If this is the case, the current model of each language (`python`, `java`, `kotlin`) will be fine-tuned with the database entries. If the improved model has a higher accuracy on the same test data as the current model (which is interacting with end users), then there will be a switch of the two models. The current model will be archived on the Mongo DB and the new one will be automatically used by the `service-predict` for future requests. 

## service-predict

The service predict directory consists of two main files. The `app.py` file and the `tests.py` file. The service is embedded in the flask web frame work such as the other services in this project. Furthermore, it is containerised as an individual docker file. 

The `app.py` respectively the function predict() checks for a request body (in .json format) and extracts the two variables `lang_name` and `tok_ids`. `lang_name` stores the name of the programming language as a string, whereas the array `tok_ids` stores all the token id's. These tokens were returned by the lexing function. The return value of the `predict()` is an array of `h_code_values`. These are the predicted classification of the SHModel and are responsible for the final colour of the returned source code to the end user. A model must be trained before the prediction function is called by an end-user. A newly invoked model, which has not been trained does not return anything meaningful. 

## web-api
...



### Authors

This project has been built by team Hack3rz:

- [Michael Ziörjen](https://github.com/miczed)
- [Sebastian Richner](https://github.com/SRichner)
- [Michael Blum](https://github.com/admi22)
- [Nicola Crimi](https://github.com/ncrimi)
- [Pascal Emmenegger](https://github.com/pemmenegger)

It is based on the following libraries:
- [UZH-ASE-AnnotationWS-FormalModel](https://github.com/MEPalma/UZH-ASE-AnnotationWS-FormalModel)
- [UZH-ASE-AnnotationWS-BaseLearner](https://github.com/MEPalma/UZH-ASE-AnnotationWS-BaseLearner)
