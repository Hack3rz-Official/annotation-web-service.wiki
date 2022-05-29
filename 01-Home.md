## Introduction
A syntax highlighting web service based on AI. It enables online vendors to efficiently provide better syntax highlighting for their users in a fast way. Its main advantage compared to existing syntax highlighting services is that it does not only work for correct and complete code but is also highly effective for incorrect or incomplete code.

Currently, our Annotation WebService supports Python3, Java, and Kotlin.

Please read the [project instructions](https://seal-uzh.notion.site/Annotation-WebService-b9621a3b1b5943cba21ede82d2fcbfe3) written by UZH for more details about all requirements and functionalities.

## General Overview
The following illustration depicts the general architecture of our Annotation WebService. It consists of two main flows namely the Syntax Highlighting Flow which is colored in red and the Training Flow colored in blue.

![Architecture](./architecture.png)

### Syntax Highlighting Flow
The red Syntax Highlighting Flow will be executed after a user request and handles the syntax highlighting of code from the user request as input to the highlighted code as output:
1. A user is requesting syntax highlighting with source code and its corresponding programming language.
2. The source code is sent to the *Annotation Service* where it will be lexed and highlighted. The *Annotation Service* returns the lexed code to the *Web API* and stores the whole request in the database which will be later used for the Training Flow.
3. After having received the lexed code from the *Annotataion Service* the *Web API* redirects it to the *Prediction Service* where first the current model needs to be loaded from the database.
4. After having loaded the best syntax highlighting model from the database, the *Prediction Service* will return the predicted `h_code_values` to the *Web API*.
5. Finally, the *Web API* transforms the `h_code_values` and the corresponding source code to a styled HTML which will be sent to the user as highlighted code.

### Training Flow
The blue Training Flow will automatically be triggered every 5 minutes and handles the training of the syntax highlighting models. The following steps will only be executed if there is enough training data on the database:
1. The *Training Service* loads the currently best model, the training dataset and validation dataset from the database. Then, the currently best model will be finetuned on the training data.
2. If the finetuned model does have a better accuracy on the same validation dataset as the currenntly best model, the *Training Service* will store the finetuned model as the new best model in the database and flag the training and validation dataset as used which will be considered during the next Training Flow. Otherwise, nothing will happen and the Training Flow will terminate.

## Microservices
We decided on decomposing our project into microservices because we want to benefit from a reduced complexity and a more modular approach. Since performance is an essential requirement for the Annotation WebService, we have further been convinced to use microservices due to the property of scaling and monitoring each microservice individually.

We used the following core microservices:

- [Web API](./Web-API): This is the main microservice which is responsible for the syntax highlighting and is exposed to users.
- [Annotation Service](./Annotation-Service): This microservice is responsible for the lexing and highlighting of the input code.
- [Training Service](./Training-Service): This microservice is responsible for the training of the underlying syntax highlighting deep learning models.
- [Prediction Service](./Prediction-Service): This microservice is responsible for the prediction of the syntax highlighting.

Supporting the above mentioned microservices, we also used the following components:
- [Database](./Database): We store training data and trained models on a database.
- Swagger UI: We use a Swagger UI to facilitate the API documentation of our microservices.
- [Demo Frontend](./Demo): We use a demo frontend to show the functionality of the microservices.

Not only the microservices, but also those utility components are running as Docker containers. The following picture summarizes all of our Docker containers and their dependencies.

![Architecture](./containers.png)

## API Design and Documentation
RESTful APIs are the most commonly used APIs in the world of web services. They use Hypertext Transfer Protocol (HTTP) requests to create, read, update, and delete (CRUD) data. We decided on using a RESTful API because of our familiarity with it, scalability, and ability to handle various data types.

As taught in the UZH course "Software Engineering Lab" as best practices, we determined to use versioning and nouns for the resources. Since this is version 1 of the Annotation WebService, all of our endpoints have the same common structure `HOST:PORT/api/v1/<noun as resource>` for example `localhost:8085/api/v1/training`.

Moreover, we implemented a Swagger UI because we want to make the API documentation accessible in an interactive and easy to read way.

## HTML as response type
Our service returns a styled HTML snippet as a response. With this format we follow standard practice of web-based style highlighting services. Additionally, we want to provide the highest level of convenience to the users of our service, which is guaranteed by providing a response format that does not require further processing.

## Challenges
Throughout this project we faced a number of challenges that are described below.

### Interplay between Docker and Azure Cloud Functions

### No Downtime During Training
TODO

### Performance
TODO

### Training Process
TODO


## CI Pipeline and Testing
We set up GitHub Actions/Workflows for each of our project within the repository.
The tests were ran locally, to make sure that code changes did not break the respective service first. Whenever we completed working on a specific feature branch which was ready to be merged into our development branch, we created a pull request. 
A pull request triggers one of our actions, which runs the tests (with coverage) and SonarCloud.
Within SonarCloud, there are Quality Gates defined, which are based on different measures (e.g., lines of code covered by tests, bugs introduced, etc.), which need to be below or above a specified value to pass the Quality Gate. For each pull request, the SonarCloud bot directly comments inside the pull request whether the pull request passes the Quality Gate or not, and the measures together with a grade (e.g., `A` for everything is okay, passing).
The changes based on the pull request were then reviewed. If there was something that needed to be changed, we made those changes before merging the pull request into the development branch. Otherwise, if the pull request was passing the Quality Gate, it was merged into our development branch.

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

## Performance Analysis
The processing speed and the throughput capacity of our service is of crucial importance in order to provide a useful and reliable service to our clients. We created a local analysis of our service's performance with benchmark files and averaged the results over multiple test runs. The hardware used for the performance analysis: MacBook Pro (2021), Apple M1 Pro chip, 16GB RAM.
The results can be seen in the table below:

| Language | File size | Avg (ms) | Median (ms) |
| -------- | --------- | -----------: | ----------: |
| Java | small | 62  | 52
| Java | medium | 100  | 96
| Java | large | 239  | 239
| Python | small | 94  | 91
| Python | medium | 188  | 182
| Python | large | 369  | 363
| Kotlin | small | 84  | 78
| Kotlin | medium | 164  | 161
| Kotlin | large | 427  | 428

We draw the following conclusions:
- Performance on small (25 loc) and medium (150 loc) files is satisfying and strictly below 200ms for all languages.
- Large files (500+ loc) do take longer with median times around 250-450ms. In general we observe a positive linear correlation between file size and response time.
- Java files are processed significantly faster compared to Python and Kotlin files.
- The overall performance or our service is satisfying with a median response time of 138ms on a mixed data set.

![Benchmark Performance](./aws_perf_mixed.png)

We furthermore tested how our application deals with multiple concurrent requests, as it is a realistic use case that multiple users want to highlight their code simultaneously. We performed our tests in the following way: We measured the time it takes to process a bundle of benchmark files from our demo frontend (100 small, resp. 50 large Java files). Each run was performed 10 times with an increasing limit of concurrent requests (ranging from 1 to 10). The results can be seen in the graphic below. Please note that limiting factors from the browsers need to be considered. Chrome, which was used for these tests, has a hard limit of 6 concurrent outgoing requests. Nevertheless the tests should provide an idea of the performance gains when sending multiple concurrent requests.

Regarding concurrency we draw the following conclusions:
- Our service can handle multiple simultaneous requests.
- The improvement effect diminished at around 6 concurrent requests (likely due to browser limitation).

![Concurrency Analysis](./aws_concurrency_analysis.png)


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