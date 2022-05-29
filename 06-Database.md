## Description
Developing the Annotation WebService, a database is a critical part. It is used to store training data, i.e. annotations, and trained models. In our application the Annotation Service, Prediction Service, and Training Service interact with the database. The following parts will help you to understand the architecture of the database and how it is used.

## Technologies
The following sections describe the technologies used for the Database and reasons for their usage.

### MongoDB 
MongoDB is a NOSQL database which is known for its easy & simple control over stored data and the provision for both horizontal and vertical scaling. It gives the provision to developers to store data in the databases as per the actual requirement of the application. This type of facility can not be achieved by traditional RDBMS databases and thus the team decided to go for this option. Furthermore, it provides convenient abstractions for storing large files in the database. In our use case the model files are quite small but we wanted to pick a solution that could eventually also handle much larger model files. 

## Collections
For the Annotation WebService we use the following two different collections in our database.

### Annotations
An annotation represents a syntax highlighting request made by a user. It is stored by the Annotation Service not only with the source code and its programming language provided by the user but also with the corresponding lexing tokens and highlighting tokens as well as highlighted code for testing or debugging purposes. 

Since the annotation data is only consumed by the Training Service as training data, it is critical that we do not store the same training data twice which would affect a proper training. Therefore, we set a composite primary key consisting of the programming language together with the lexing tokens.

```
{
    "_id": {
        "language": "JAVA",
        "lexingTokens": [35, 9, 102, 59, 35, 48, 102, 57, 58, 59, 102, 65, 102, 65, 102, 57, 55, 58, 63, 60, 60, -1]
    },
    "sourceCode": "public class Test { public void test() { System.out.println(\"Hello World\"); } }",
    "highlightingTokens": [1, 1, 5, 0, 1, 1, 6, 0, 0, 0, 0, 0, 0, 0, 9, 0, 3, 0, 0, 0, 0, 0],
    "highlightingCode" : "<!DOCTYPE html>\n<html>\n<style>\n.ANY {\n    color: black;\n    font-weight: normal;\n    font-style: normal;\n}\n.KEYWORD {\n    color: blue;\n    font-weight: bold;\n    font-style: normal;\n}\n.LITERAL {\n    color: lightskyblue;\n    font-weight: bold;\n    font-style: normal;\n}\n.CHAR_STRING_LITERAL {\n    color: darkgoldenrod;\n    font-weight: normal;\n    font-style: normal;\n}\n.COMMENT {\n    color: grey;\n    font-weight: normal;\n    font-style: italic;\n}\n.CLASS_DECLARATOR {\n    color: crimson;\n    font-weight: bold;\n    font-style: normal;\n}\n.FUNCTION_DECLARATOR {\n    color: fuchsia;\n    font-weight: bold;\n    font-style: normal;\n}\n.VARIABLE_DECLARATOR {\n    color: purple;\n    font-weight: bold;\n    font-style: normal;\n}\n.TYPE_IDENTIFIER {\n    color: darkgreen;\n    font-weight: bold;\n    font-style: normal;\n}\n.FUNCTION_IDENTIFIER {\n    color: dodgerblue;\n    font-weight: normal;\n    font-style: normal;\n}\n.FIELD_IDENTIFIER {\n    color: coral;\n    font-weight: normal;\n    font-style: normal;\n}\n.ANNOTATION_DECLARATOR {\n    color: lightslategray;\n    font-weight: lighter;\n    font-style: italic;\n}\n</style>\n<pre>\n<code class=\"KEYWORD\">public</code> <code class=\"KEYWORD\">class</code> <code class=\"CLASS_DECLARATOR\">Test</code> <code class=\"ANY\">{</code> <code class=\"KEYWORD\">public</code> <code class=\"KEYWORD\">void</code> <code class=\"FUNCTION_DECLARATOR\">test</code><code class=\"ANY\">(</code><code class=\"ANY\">)</code> <code class=\"ANY\">{</code> <code class=\"ANY\">System</code><code class=\"ANY\">.</code><code class=\"ANY\">out</code><code class=\"ANY\">.</code><code class=\"FUNCTION_IDENTIFIER\">println</code><code class=\"ANY\">(</code><code class=\"CHAR_STRING_LITERAL\">\"Hello World\"</code><code class=\"ANY\">)</code><code class=\"ANY\">;</code> <code class=\"ANY\">}</code> <code class=\"ANY\">}</code>\n</pre>\n</html>",
}
```

After a successful training achieving a model with a higher accuracy, the Training Service will update the used training data with the following fields:
```
{
    ...
    "trainedTime" : ISODate("2022-05-16T10:30:15.885Z") # if used for training
    # OR
    "validatedTime" : ISODate("2022-05-16T10:30:15.885Z") # if used for validation
    ...
}
```

### Models
A model represents a trained Syntax Highlighting Model.

```
{
    "_id" : ObjectId("628227b78747b4a9b34b1a59"),
    "file" : ObjectId("628227b78747b4a9b34b1a57"),
    "language" : "JAVA",
    "createdTime" : ISODate("2022-05-16T10:30:15.866Z"),
    "accuracy" : 0.939276236429433,
    "trainingDataAmount" : 160,
    "validationDataAmount" : 40
}
```