## Description
The Training Service has been built on top of [UZH-ASE-AnnotationWS-BaseLearner](https://github.com/MEPalma/UZH-ASE-AnnotationWS-BaseLearner). It is mainly responsible for training the Syntax Highlighting Model provided by UZH-ASE-AnnotationWS-BaseLearner. After having conducted a successful training with a Syntax Highlighting Model achieving a higher accuracy, it stores the Syntax Highlighting Model on our database where the Prediction Service can access it.

## Technologies

### MongoDB 
TODO, why?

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

### Models
A model represents a trained Syntax Highlighting Model.

## Sources
- https://www.cosmicpython.com/book/chapter_02_repository.html
- https://docs.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/infrastructure-persistence-layer-design