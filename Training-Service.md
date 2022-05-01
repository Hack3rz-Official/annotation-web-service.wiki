![example workflow](https://github.com/Hack3rz-Official/annotation-web-service/actions/workflows/training-service-sonarcloud.yml/badge.svg)
![example workflow](https://github.com/Hack3rz-Official/annotation-web-service/actions/workflows/training-service-dockerhub.yml/badge.svg)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=training-service&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=training-service)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=training-service&metric=coverage)](https://sonarcloud.io/summary/new_code?id=training-service)

## Description
The Training Service has been built on top of the [UZH-ASE-AnnotationWS-BaseLearner](https://github.com/MEPalma/UZH-ASE-AnnotationWS-BaseLearner). It is responsible for    on the UZH responsible for training & switching models. The train service will be executed in an interval of 300 seconds. The service will check for each language if there is enough training data stored on the Mongo DB (batch size 100). If this is the case, the current model of each language (`python`, `java`, `kotlin`) will be fine-tuned with the database entries. If the improved model has a higher accuracy on the same test data as the current model (which is interacting with end users), then there will be a switch of the two models. The current model will be archived on the Mongo DB and the new one will be automatically used by the `service-predict` for future requests. 

## Technologies
- **Python:** Since the underlying UZH-ASE-AnnotationWS-BaseLearner is written in Python we also decided to code this microservice in Python. Python is also considered Plus, it is very convenient for 

The benefits of making Python the perfect solution for machine learning and AI-driven projects include simplicity and consistency, flexibility, access to powerful AI and machine learning (ML) libraries and frameworks, platform independence, and large communities.

 
- **Flask**: When it comes to web development on Python, there are two frameworks that are widely used: Django and Flask. Django is older, more mature, and a little bit more popular. On GitHub, this framework has around 28k stars, 1.5k contributors, ~170 releases, and more than 11k forks. On StackOverflow, roughly 1.2% of questions asked in a given month are related to Django.

Flask, although less popular, is not far behind. On GitHub, Flask has almost 30k stars, ~445 contributors, ~21 releases, and almost 10k forks. On StackOverflow, up to 0.2% of questions asked in a given month are related to Flask.

Even though Django is older and having a slightly bigger community, Flask has its strengths. From the ground up, Flask was built with scalability and simplicity in mind. Flask applications are known for being lightweight, mainly when compared to their Django counterparts. Flask developers call it a microframework, where micro (as explained here) means that the goal is to keep the core simple but extensible. Flask won’t make many decisions for us, such as what database to use or what template engine to choose. Lastly, Flask also has extensive documentation that address everything that developers need to start.

Being lightweight, easy to adopt, well-documented, and popular, Flask is a very good option for developing RESTful APIs.



# Training Process


1. Load data from database
2. If more than training data batch size, then train
3. ?train models
4. ?Compute accuracy of new model and store better model on database


## Training Service ##

[![Build Status](https://travis-ci.org/usaa/sonar-quality-gates.svg?branch=master)](https://travis-ci.org/usaa/sonar-quality-gates)
[![Sonar Quality Gate Badge](https://sonarcloud.io/api/project_badges/measure?project=sonar-quality-gates&metric=alert_status)](https://sonarcloud.io/dashboard?id=sonar-quality-gates)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)

This Gradle plugin will use the SonarQube API to verify the state of a given project's quality gate(s).

This plugin requires that you also apply and configure the SonarQube plugin and have SonarQube server version 6.3+.

If the project does not already exist within SonarQube, it will be created.

### Version compatibility
| Sonar version | Plugin Version |
|---|---|
| 6.3+ | 3.+ |
| 5.6 - 7.0 | 1.+ |

#### Usage:
```
// build.gradle
buildscript {
  dependencies {
    classpath "org.sonarsource.scanner.gradle:sonarqube-gradle-plugin:2.2.1"
    classpath "com.usaa.plugin.gradle:sonarqube-quality-gates:3.0.0"
  }
}
apply plugin: 'org.sonarqube'
apply plugin: 'sonarqube-quality-gates'
```

#### Gradle Tasks
```
SonarQube Utility tasks
-----------------------
applyQualityGate - Applies SonarQube quality gate to project
applyQualityProfile - Applies SonarQube quality profile to project
verifySonarqubeQualityGates - Verifies no quality gate errors exist for project
```

Ex) `./gradlew applyQualityGate applyQualityProfile sonarqube verifySonarqubeQualityGates` will execute the entire 
workflow, including the sonar scan.

#### Optional Configuration:
Any of the following options are available. You can override one or all as required.
```
sonarqubeQualityGate {
  sleep '1000' // the amount of time to sleep between api calls while scan is queued. Time is in milliseconds. Default: 1000
  maxWait '1800000' // the amount of time to wait for scan to complete before failing. Time is in milliseconds. Default: 1800000 (30min)
  gate 'Sonar way' // override default gate
  profile 'Sonar way' // override default profile
  username ''
  password ''
  apiKey ''
}
```

**Default Settings**

```
sleep '1000'
maxWait '1800000'
gate 'SonarQube way'
profile 'Sonar way'
```

#### Permissions
Permissions can be set via the `sonarqubeQualityGate` closure or via system properties. Note that precedence is important for determining which value is used.

**Username**
1. Closure
2. sonar.quality.username (System Property)

**Password**
1. Closure
2. sonar.quality.password (System Property)

**Api Key**
1. Closure
2. sonar.quality.login (System Property)
3. sonar.login (System Property)

System properties can be set within the `gradle.properties` file.
```properties
systemProp.sonar.login=<token>
```


Note: This project is not affiliated in anyway with the SonarQube project.