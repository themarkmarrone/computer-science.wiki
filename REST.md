# REST (REpresentational State Transfer)


- [Key principles of REST:](#key-principles-of-rest)
  - [Client — server separation](#client--server-separation)
  - [Stateless](#stateless)
  - [Uniform interface](#uniform-interface)
  - [Layered system](#layered-system)
  - [Cacheable](#cacheable)
  - [Code-on-demand](#code-on-demand)
- [Richardson Maturity Model](#richardson-maturity-model)
- [CRUD](#crud)
- [Contract First](#contract-first)
- [Code First](#code-first)

REST is a software architectural style that defines constraints for organizing web systems.

RESTful, or REST-compliant, refers to an implementation that adheres to the principles of REST. A RESTful system follows a set of guidelines and constraints to ensure that it meets the requirements of the REST architecture.


## Key principles of REST:

- ***[Client-Server Architecture](#client--server-separation)***: The client and server are separate entities that communicate over a network. The client is responsible for user interface and interaction, while the server handles data storage, processing, and management.

- ***[Stateless](#stateless)***: Each request from the client to the server must contain all the necessary information for the server to understand and process the request. The server does not maintain any client state between requests, treating each request as independent and self-contained.

- ***[Uniform Interface](#uniform-interface)***: RESTful systems have a uniform interface that allows clients to interact with resources through well-defined methods and representations. This includes the use of standard HTTP methods (GET, POST, PUT, DELETE) for manipulating resources and using URIs (Uniform Resource Identifiers) to uniquely identify resources.

- ***[Layered system](#layered-system)***: Between the client and the server there might be a number of servers in the middle 

- ***[Cacheable](#cacheable)***:  This means that the data the server sends contain information about whether or not the data is cacheable

- ***[Code-on-demand](#code-on-demand)***(optional): The client can request code from the server

### Client — server separation

The client and the server act independently, each on its own, and the interaction between them is only in the form of requests, initiated by the client only, and responses, which the server send to the client only as a reaction to a request. The server just sits there waiting for requests from the client to come. The server doesn’t start sending away information about the state of some resources on its own.

### Stateless

Stateless means the server does not remember anything about the user who uses the API. It doesn’t remember if the user of the API already sent a GET request for the same resource in the past, it doesn’t remember which resources the user of the API requested before, and so on.

Each individual request contains all the information the server needs to perform the request and return a response, regardless of other requests made by the same API user.

### Uniform interface

This constraint has 4 parts:

- The request to the server has to include a resource identifier
- The response the server returns include enough information so the client can modify the resource
- Each request to the API contains all the information the server needs to perform the request, and each response the server returns contain all the information the client needs in order to understand the response.
- Hypermedia as the engine of application state — this may sound a bit cryptic, so let’s break it down: by application we mean the web application that the server is running. By hypermedia we refer to the hyperlinks, or simply links, that the server can include in the response. The whole sentence means that the server can inform the client , in a response, of the ways to change the state of the web application. If the client asked for a specific user, the server can provide not only the state of that user but also information about how to change the state of the user, for example how to update the user’s name or how to delete the user. It is easy to think about the way it’s done by thinking about a server returning a response in HTML format to a browser (which is the client). The HTML will include tags with links (this is the hypermedia part) to another web page where the user can be updated (for example a link to a ‘profile settings’ page). To put all of this in perspective, most web pages do implement hypermedia as the engine of application state, but the most common web APIs do not adhere to this constraint.
  
The result of the uniform interface is that requests from different clients look the same, whether the client is a chrome browser, a linux server, a python script, an android app or anything else.

### Layered system

Between the client who requests a representation of a resource’s state, and the server who sends the response back, there might be a number of servers in the middle. These servers might provide a security layer, a caching layer, a load-balancing layer, or other functionality. Those layers should not affect the request or the response. The client is agnostic as to how many layers, if any, there are between the client and the actual server responding to the request.

### Cacheable

This means that the data the server sends contain information about whether or not the data is cacheable. If the data is cacheable, it might contain some sort of a version number. The version number is what makes caching possible: since the client knows which version of the data it already has (from a previous response), the client can avoid requesting the same data again and again. The client should also know if the current version of the data is expired, in which case the client will know it should send another request to the server to get the most updated data about the state of a resource.

### Code-on-demand

This constraint is optional — an API can be RESTful even without providing code on demand.

The client can request code from the server, and then the response from the server will contain some code, usually in the form of a script, when the response is in HTML format. The client then can execute that code.


## Richardson Maturity Model

The Richardson Maturity Model is a model for classifying HTTP-based web services developed by Leonard Richardson. The model breaks down the principal elements of a REST approach into three steps. These introduce resources, http verbs, and hypermedia controls.

 - ***Level 0 - The Swamp of POX***
The starting point for the model is using HTTP as a transport system for remote interactions, but without using any of the mechanisms of the web. Essentially what you are doing here is using HTTP as a tunneling mechanism for your own remote interaction mechanism, usually based on Remote Procedure Invocation.
**One URL, one method**. This is the level that most SOAP services fall into.

- ***Level 1 - Resources***
The first step towards the Glory of Rest in the RMM is to introduce resources. So now rather than making all our requests to a singular service endpoint, we now start talking to individual resources. At Level 1, the API starts to focus on identifying resources using URIs. Each resource is accessed through a unique URI, and different operations are performed on the resources using standard HTTP methods (GET, POST, PUT, DELETE). However, the API does not utilize the full potential of HTTP and still relies heavily on RPC-style calls.
**Many URLs, one method**.

- ***Level 2 - HTTP Verbs***
Level 2 represents a more advanced level of RESTfulness. The API leverages the full range of HTTP methods to perform operations on resources. It uses GET for retrieving resource representations, POST for creating resources, PUT for updating resources, and DELETE for deleting resources. The API design aligns more closely with the principles of REST and the semantics of HTTP.
**Multiple URLs, multiple methods** (HTTP Verbs, HTTP semantic methods)

- ***Level 3 - Hypermedia Controls***
Level 3 is the most advanced level of RESTfulness. It is also the most rarely achieved. At this level, the API is truly hypertext-driven. The API includes hypermedia in its responses, which enables clients to dynamically navigate to the appropriate resource by traversing the hypermedia links. The API design is truly aligned with the principles of REST and the semantics of HTTP.
All from level 2, plus an ability API of self-documenting (GET requests can return a list of URLs with possible actions)

## CRUD

CRUD is an acronym for Create, Read, Update, and Delete. It is a set of operations we get servers to execute (POST, GET, PUT, DELETE). These operations are the standard set of operations we perform on data.

### Idempotent HTTP methods
**OPTIONS**, **GET**, **HEAD**, **PUT**, **DELETE**
Idempotent HTTP methods could be repeated if request failed.

### Safe HTTP methods
**OPTIONS**, **GET**, **HEAD**

Safe HTTP methods could be cashed (by browser, proxy, gateway server). 

## Ways of creating front-end and back-end:

- Contract First
- Code First

## Contract First

### Pros

- parallel work
- possible code generation (stubs, mocks)
- higher level of abstraction, less implementation-specific details
- better design and easier code reusing

### Cons

- more effort on start
- extra costs to maintaining and updating a contract

## Code First

### Pros

- easy to get a contract with generation from code
- auto-sync between contract and code with contract generation

### Cons

- no parallel work
- more chaotic contract
- higher coupling with implementation details (programming language, platform)

## _Links_
- [А ваша служба является RESTful? Все что необходимо/обязательно знать про веб службы и REST](https://habr.com/ru/post/319984/)