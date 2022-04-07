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


## service-predict
The service predict directory consists of three files. The _model_ directory, the _app.py_ file and the _tests.py_ file. The service is embedded in the flask web frame work such as the other services in this project. Furthermore, it is containerised as an individual docker file. 

In the _model_ directory the current models are fetched from the Mongo-DB before the actual tr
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
