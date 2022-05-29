## Introduction
A syntax highlighting web service based on AI. It enables online vendors to efficiently provide better syntax highlighting for their users in a fast way. Its main advantage compared to existing syntax highlighting services is that it does not only work for correct and complete code but is also highly effective for incorrect or incomplete code.

Currently, our Annotation WebService supports Python3, Java, and Kotlin.

Please read the [project instructions](https://seal-uzh.notion.site/Annotation-WebService-b9621a3b1b5943cba21ede82d2fcbfe3) written by UZH for more details about all requirements and functionalities.

## General Overview
The following illustration depicts the general architecture of our Annotation WebService. It consists of two main interaction flows namely the Syntax Highlighting Flow and the Training Flow. The Syntax Highlighting Flow consists of a request to the Annotation Service (green) and a subsequent request to the Prediction Service (orange). The Training Flow is independent of the Syntax Highlighting flow and is depicted in violet. 

> Please note that for readability reasons, the NGINX load balancer was omitted from the illustration. An overview of the full architecture is depicted further below.

![image](https://user-images.githubusercontent.com/1773261/170889168-9014b489-91d9-40eb-bcb3-6f69696a555f.png)

### Syntax Highlighting Flow
The Syntax Highlighting Flow is triggered when a user sends a request to highlight source code to the Web API. It consists of the following steps:
1. A user is requesting syntax highlighting for some provided source code and its corresponding programming language (1).
2. The source code is sent to the *Annotation Service* where it will be lexed (2.1). The *Annotation Service* returns the lexed code to the *Web API* (2.2) and asynchronously highlights the code and stores it in the database (2.3) which will be later used for the Training Flow.
3. After having received the lexed code the *Web API* forwards the received lexing tokens to the *Prediction Service* (3.1). The *Prediction Service* uses the underlying deep learning model to predict the highlighting of the codes and returns the highlighting tokens (3.2). Furthermore, it will asynchronously check if there is a better model in the database (3.3) and update it if that is the case (3.4).
4. The Web API will use the highlighting tokens to highlight the code and return it as HTML to the client (4).

### Training Flow
The Training Flow will automatically be triggered every 5 minutes and handles the training of the syntax highlighting models. The following steps will only be executed if there is enough training data on the database:
1. The *Training Service* loads the currently best model (5.1) as well as the training and validation dataset from the database(5.2). Subsequently, the current best model will be fine-tuned on the training data.
2. If the fine-tuned model does have a better accuracy on the same validation dataset as the current best model, the *Training Service* will store the fine-tuned model as the new best model in the database (5.4) and flag the training and validation dataset as used (5.3) which will be considered during the next Training Flow. If the accuracy could not have been improved, the flow terminates and no model is updated and no data is flagged.

The Training Flow can also be triggered manually by using the respective endpoint on the Training Service.

## Micro Services
The project is decomposed in a number of micro services with their respective docker containers. In addition to the micro services developed by our team, a number of additional components have been used.

We implemented the following four micro services:

- [Web API](./05-Web-API): This is the main micro service which is responsible for orchestration of the syntax highlighting. It acts as a gateway to our application and is the only micro service that is directly exposed to the user.
- [Annotation Service](./02-Annotation-Service): This micro service is responsible for the lexing of the input code and for persisting it to the database with additional highlighting for training purposes.
- [Prediction Service](.03-/Prediction-Service): This micro service is responsible for the prediction of the syntax highlighting.
- [Training Service](./04-Training-Service): This micro service is responsible for the training (i.e., fine-tuning) of the underlying deep learning model.

Supporting the above mentioned micro services, we also used the following components:
- [Database](./06-Database): For storing both the model files and the annotations of the source code.
- Swagger UI: Swagger UI was used to facilitate the API documentation of all our micro services.
- Load Balancer: To address the scaling and redundancy requirements an [NGINX](https://www.nginx.com/) load balancer was used.
- [Demo Frontend](./07-Demo): A demo frontend to show the functionality of the micro services.

All the micro services and components listed above run in their own individual docker container. The following image illustrates the docker setup of this project:

![image](https://user-images.githubusercontent.com/1773261/170890062-4a8051f5-524e-481a-aba6-8660d2353f34.png)

## API Design and Documentation
RESTful APIs are the most commonly used APIs in the world of web services. They use Hypertext Transfer Protocol (HTTP) requests to create, read, update, and delete (CRUD) data. We decided on using a RESTful API because of our familiarity with it, scalability, and ability to handle various data types.

As taught in the UZH course "Software Engineering Lab" as best practices, we determined to use versioning and nouns for the resources. Since this is version 1 of the Annotation WebService, all of our endpoints have the same common structure `HOST:PORT/api/v1/<noun as resource>` for example `localhost:8085/api/v1/training`.

Moreover, we implemented a Swagger UI because we want to make the API documentation accessible in an interactive and easy to read way.

## HTML as response type
Our service returns a styled HTML snippet as a response. With this format we follow standard practice of web-based style highlighting services. Additionally, we want to provide the highest level of convenience to the users of our service, which is guaranteed by providing a response format that does not require further processing.

## CI Pipeline and Testing
We set up GitHub Actions/Workflows for each of our project within the repository.
The tests were ran locally, to make sure that code changes did not break the respective service first. Whenever we completed working on a specific feature branch which was ready to be merged into our development branch, we created a pull request. 
A pull request triggers one of our actions, which runs the tests (with coverage) and SonarCloud.
Within SonarCloud, there are Quality Gates defined, which are based on different measures (e.g., lines of code covered by tests, bugs introduced, etc.), which need to be below or above a specified value to pass the Quality Gate. For each pull request, the SonarCloud bot directly comments inside the pull request whether the pull request passes the Quality Gate or not, and the measures together with a grade (e.g., `A` for everything is okay, passing).
The changes based on the pull request were then reviewed. If there was something that needed to be changed, we made those changes before merging the pull request into the development branch. Otherwise, if the pull request was passing the Quality Gate, it was merged into our development branch. The picture below shows the automated GitHub actions that are triggered for each pull-requests:

<img width="916" alt="Screenshot 2022-05-29 at 14 55 34" src="https://user-images.githubusercontent.com/1773261/170890222-bb863aa3-63a9-4ec0-a0af-eb3b6ecf67d9.png">

To create a versioned docker image (release), a commit can be tagged on GitHub with a release version (e.g., `v1.2.3`). This also triggers a GitHub action which creates a new versioned image and releases it on Docker Hub.

### Testing
For each service, we set up tests according to the specific language and frameworks used.
For the Java based service, we used [JUnit](https://junit.org/junit4/) to write unit tests. For the Python based services (training and prediction service) we used [unittest](https://docs.python.org/3/library/unittest.html) and wrote unit tests and integration tests. Finally, for the web-api service, we used [Jest](https://jestjs.io).
These tests were ran both locally and as part of our GitHub workflows, to make sure that code changes were not breaking the services and pull requests could be merged into our development branch.

We also used [k6](https://k6.io) for load-testing. The script can be found within this repository in the [load-tester](https://github.com/Hack3rz-Official/annotation-web-service/tree/develop/load-tester) sub-folder. It can be used to define multiple stages and specify a duration and amount of concurrent requests each. We used this to see how the service behaves under load and whether we needed to make changes to improve performance. It also allowed us to analyze the different services' response times and identify potential bottlenecks. 

## Code Documentation
TODO (Google Style guide, why?)

## Demo
A frontend application for testing our service with real source code files is part of this project and available at port :80. Please refer to the [Demo Wiki](./Demo) for detailed instructions.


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