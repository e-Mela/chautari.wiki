### Introduction

OpenAPI is a specification to generate a service contract for modern APIs. 

![OpenAPI 3](https://avatars3.githubusercontent.com/u/16343502?v=3&s=200)

> The OpenAPI Specification (OAS) defines a standard, programming language-agnostic interfaces description for REST APIs, which allows both humans and computers to discover and understand the capabilities of a service without requiring access to source code, additional documentation, or inspection of network traffic. When properly defined via OpenAPI, a consumer can understand and interact with the remote service with a minimal amount of implementation logic. Similar to what interface descriptions have done for lower-level programming, the OpenAPI Specification removes the guesswork in calling a service.

For more information - [OpenApi Doc](http://spec.openapis.org/oas/v3.0.3)


### Generating Stubs Code 

#### Download openapi-generator-cli jar from maven repository
Openapi-generator-cli jar file can be downloaded from the maven repository directly from the browser [[click here to download](https://repo1.maven.org/maven2/org/openapitools/openapi-generator-cli/3.3.0/openapi-generator-cli-3.3.0.jar)]or using the terminal as shown below.

```bash
wget -O openapi-generator.jar https://repo1.maven.org/maven2/org/openapitools/openapi-generator-cli/3.3.0/openapi-generator-cli-3.3.0.jar
```
![download-code-gen](https://github.com/e-Mela/chautari/blob/master/download-openapi-generator.gif)


#### Generating Code
  
 - **Using terminal**

   Run the following comments in your favorite terminal.

```bash
 java -jar openapi-generator.jar generate -l spring -i chautari-rental-service.yml -o tmp --model-package org.emela.chautari.model 
```
 - **Using IntelliJ IDE**

 There should be an **Edit Generation Setting** option on the right top section of the window when OpenApi contract file is opened on IntelliJ IDE. Fill with following setting arguments.
 > specification path : `<path of service-contract file>`

 > generate file to: `<path for generated stub files>`

 > generator path: `<path of downloaded openapi-generator jar file>`

 > language: `spring --model-package org.emela.chautari.model`


![CodeGen](https://github.com/e-Mela/chautari/blob/master/code-gen-intellij.gif)
 
Lastly, copy generated models and interfaces into the project from `tmp` folder.

Reference: 
* OpenAPI: https://www.openapis.org/
* OpenAPI Specification: https://swagger.io/docs/specification/about/
* OpenAPI generator : https://openapi-generator.tech/
