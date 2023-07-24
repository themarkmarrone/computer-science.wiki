# API Documentation

## OpenAPI

OpenAPI, formerly known as the Swagger Specification, is an open standard for defining and documenting RESTful APIs. It provides a machine-readable format (in YAML or JSON) that describes the structure, endpoints, parameters, request/response formats, and other details of the API.

OpenAPI allows developers to create a comprehensive and standardized documentation for their APIs, making it easier for developers and users to understand and interact with the API. Some key features of OpenAPI include:

- ***API Structure***: OpenAPI defines the overall structure of the API, including the base URL, available endpoints, and their corresponding HTTP methods (GET, POST, PUT, DELETE, etc.).

- ***Request/Response Formats***: OpenAPI allows you to specify the expected data formats for request payloads and response bodies, including content types (e.g., JSON, XML) and schema definitions.

- ***Parameters***: You can define the parameters that can be passed in the API requests, such as query parameters, path parameters, request headers, and request bodies. OpenAPI provides a way to specify parameter types, data formats, and validation rules.

- ***Error Handling***: OpenAPI allows you to define the possible error responses and their corresponding HTTP status codes, error messages, and error structures. This helps in standardizing error handling across the API.

- ***Authentication and Security***: OpenAPI supports the documentation of authentication methods and security requirements for accessing the API. It can specify authentication schemes, such as API keys, OAuth, or JWT, and provide guidelines for securing API endpoints.

- ***Interactive Documentation***: OpenAPI specifications can be used to generate interactive API documentation, such as Swagger UI. This documentation allows developers and users to explore and test the API endpoints, view sample requests and responses, and understand the API behavior.

OpenAPI promotes consistency, reusability, and interoperability by providing a common language for describing APIs. It helps developers, clients, and third-party integrators to better understand the API structure, available endpoints, expected inputs/outputs, and overall functionality.

Many tools and frameworks support OpenAPI, allowing automatic generation of API documentation, client SDKs, and server stubs based on the specification. This makes it easier to create and maintain well-documented and easily consumable APIs.

### Pros

- Generate accurate documentation
- Create stub code for API development
- Build mock servers to prototype the interface
- Test that API requests and responses match the intended contract

### Structure

A document written to the OpenAPI specification can use either JSON or YAML to express the API’s capabilities. These formats are interchangeable and include the same elements.

There are three primary areas in every OpenAPI document:

- **Endpoints** (i.e. paths appended to the server URL) and the HTTP methods they support. For each method, any parameters that may or must be included in the request and the response formats for the possible HTTP response codes are specified.
- **Reusable components** that can be used across multiple endpoints in the API, such as common request parameters and response formats.
- **Meta information**, including the title, version, and description of the API, authentication method, and location of the API servers.

## Swagger

Swagger is an open-source software framework that allows developers to design, build, document, and consume RESTful APIs. It provides a set of tools and specifications for work with OpenAPI that help streamline the API development process and enable interoperability between different systems.

By using Swagger, developers can design and document their APIs in a standardized and consistent manner. It enhances collaboration between frontend and backend developers, enables automated API documentation, and simplifies the process of generating client code for consuming APIs.

Swagger has become a popular choice for API development and documentation due to its ease of use, extensive tooling support, and widespread adoption in the developer community. It helps improve the development workflow and promotes the adoption of best practices for building well-documented and interoperable RESTful APIs.

### Tools

- **Swagger Editor** - API editor for designing APIs with the OpenAPI Specification
- **Swagger UI** - Visualize OpenAPI Specification definitions in an interactive UI
- **Swagger Codegen** - Generate server stubs and client SDKs from OpenAPI Specification definitions

### Possibilities

- API Design
- API Development
- API Documentation
- API Testing
- API Mocking and Virtualization
- API Governance
- API Monitoring

### Known limitations

Cannot be used for documenting APIs with one URL and one method (level 0 from the Richardson Maturity Model [HTTP](https://github.com/themarkmarrone/computer-science/wiki/HTTP)), e.g., JSON-RPC

## apiDoc

It positions itself as Inline Documentation for RESTful web APIs. apiDoc creates documentation from API annotations in your source code.

### Pros

- It generates an API web page as structured documentation.
- It supports versioning and comparison between versions.
- You possibly may use it with JSON-RPC as well.

### Cons

- As far as I got from their presentation, support only Code first approach.
- It's Less powerful than Swagger tools.

## Postman

The salient features of the Postman documentation generator include:

- It supports markdown syntax. Markdown is generic documentation syntax, that you should’ve usually noticed on any Github project. It allows making styling and text formatting more familiar and easier.
- No specific syntax/requirements for creating documentation. The request and collection info is utilized in the best way to generate documentation.
- It can be published to a public URL or to a custom domain (for enterprise users).
- Generates code snippets for making calls to the API in different languages like C#, PHP, Ruby, Python, Node, etc.

## _Links_
- [Postman API documentation](https://www.postman.com/api-platform/api-documentation/)