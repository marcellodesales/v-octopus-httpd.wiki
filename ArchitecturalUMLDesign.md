
# Introduction 

This is the architectural design the webserver, basically an instance of the UML Class Diagram. The idea is to respect the good principles of Object-Oriented Programming and Design-Patterns. In this way, we want to achieve the basic good principles in Object-Oriented Programming defined as "Loosely Coupling, High Cohesion". More about it can be read at [http://javaboutique.internet.com/tutorials/coupcoh/ Coupling and Cohesion: The Two Cornerstones of OO Programming].

Similarly, thinking about evolving this Web Server to offer not only the default HTTP requests, but any other types to better support other technologies such as WEBDAV, REST, etc. As a consequence, a serious refactoring is necessary in order to change this scenario and the basic of Design-Pattern is to "Program to an interface, not an implementation". The Gamma, author from the Gang of Four (Go4) discussed this and other patterns at [http://www.artima.com/lejava/articles/designprinciples.html Design Principles].

# Details 

The architecture is defined as follows:

http://v-octopus.googlecode.com/svn/trunk/voctopusHttpd/docs/modeling/ArchitecturalDesign.cld.jpg

This vOctopus Web Server continues being aggregated by a pool of client connections, this time encapsulated by HttpClientConnection. It just then depends on the HttpRequest and HttpResponse interfaces. These interfaces contain the Singleton of the HttpConfigurationMediator.

## Resquest-Response Mediator 

 * A Request-Response mediator was introduced in order to provide a central way to mediate the request-response logic;

## Http Request Interpreter 

 * The HTTP Request Interpreter was improved in a way to support the complete concept of an Interpreter, composed by Non-Terminal and Terminal expressions;

 * By interpreting the HTTP Request, the Interpreter uses the Interpreter Context to have the correct implementation of the HTTP Request for either a web content, a Script execution or a web service request from the HTTP Request Factory;

## Http Request 

 * The Http requests are broken down into 3 different types of requests: Content, Script and Web Service based requests. Each of them are going to be responsible to handle a given type of request. 

 * Having an HTTP request, then a chain of responsibility starts and an HTTP request handler implementation is obtained from the factory that can handle that type of request;

### Http Request Handlers 

 *Http Web Content
 *Http Script Execution
 *Http Web Service Execution

## Http Response 

 *Decorators for all Http Request Handlers
 