**_UNDER DISCUSSION_**
Besides Java Source Code ([compliant with Java 1.8](https://www.oracle.com/technetwork/java/javase/8-compatibility-guide-2156366.html#A999097)) the deegree project accepts source code in the following formats:
- JavaScript  must compile with either 
   - Mozilla Rhino and Maven Plugin using [Rhino JavaScript Compiler ](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/Rhino/JavaScript_Compiler))
   - native with Nashorn Script Engine
- Groovy 
- Kotlin
- Scala

We do not recommend to use the following interfaces and extension mechanism of the JVM:
- Java Native Interface (JNI) for calling native applications or libraries written in C, C++ or assembler code!