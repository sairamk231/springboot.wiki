**Microservices:**
* Microservices means collection of services
* Microservices is a design pattern to develop applcations.
* Microservice is also called as API/ REST API/ Service
* It is neither a framework nor an API
* Using microservices we can develop application with loosely coupling.
* Instead of developing all the functionalities in single application(Monolith architecture) we will divide them into multiple service which is called microservices

**Challenges with Microservices:**

* Bounded context (Deciding how many microservices we need to develop in a project)
* Duplicate configuration (In every microservice we need to write some common configs)
* Visibility (All team members will not get the chance to work with all microservices)
* Pack of cards (If main/core microservice failed then rest of the services will become useless)

Microservices Architecture:

There is no fixed architecture for microservices.
Companies/people are customizing microservices architecture as per their project requirement.

**Components of Microservices:**

Service Registry: 
* It is used to register all the services / rest APIs available in the project.
* It will provide all services details like name, status and URL etc.

Admin Server:
* It is used to monitor and manage all the services at one place.
* It provides user interface to monitor and manage our APIs (Actuator endpoints, Log level changes without restarting server etc..)

Zipkin Server:
* It is used for distributed log tracing
* We can find which rest API/service taking more time to process a request.
* It provides user interface to monitor services/rest APIs execution details.

APIs/Services:
* It contains business logic of the Appn. 
* APIs means our RESTFul Services.
* Every API is called as one microservice.
*  Every API is responsible to perform one action/opertation
* Ex: Payment API, Report API, Admin API, Dashboard API, Search API,..etc

FeignClient:
* It is used to implement Interservice Communication
* Communication between 2 microservices. within same project is called as interservice communication

API Gateway:
* It will act as front gate for backend APIs
* It acts as mediator between end user requests and backend APIs
* We will write filters and Routers here
* Using Filter we can validate the request(security)
* Routers are used to forward the request

