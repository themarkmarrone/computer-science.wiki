# Auth types

In the context of web applications and APIs, authentication refers to the process of verifying the identity of users or clients before granting them access to protected resources. 

There are several common authentication types used in web development:

- [***Basic Authentication***](https://github.com/themarkmarrone/computer-science/wiki/Basic-Authentication): Basic Authentication is a simple authentication scheme where the client sends the username and password in plain text as part of the HTTP headers. While easy to implement, it lacks security as the credentials are transmitted without encryption.

- [***Digest Authentication***](https://github.com/themarkmarrone/computer-science/wiki/Digest-Access-Authentication): Digest Authentication is an improvement over Basic Authentication that addresses the security shortcomings. It uses a challenge-response mechanism where the server sends a nonce (a unique value) to the client, which combines it with the username, password, and other request details to create a hash. This hash is sent back to the server for verification.

- [***Token-based Authentication***](https://github.com/themarkmarrone/computer-science/wiki/Token-Based-Authentication): Token-based authentication involves issuing a token to the client upon successful login or authentication. The client includes this token in subsequent requests to access protected resources. The server validates the token to determine the client's identity and permissions. This approach is stateless as the server does not need to store session information.

- [***OAuth***](https://github.com/themarkmarrone/computer-science/wiki/OAuth): OAuth is an open standard for authorization, commonly used for granting third-party applications access to user data on behalf of the user. OAuth enables users to authenticate with their credentials on a service (known as the identity provider) and authorize another application (known as the client) to access their data on the service.

- [***OpenID Connect***](https://github.com/themarkmarrone/computer-science/wiki/Openid-Connect): OpenID Connect is an extension of OAuth 2.0 that adds authentication capabilities. It provides a way to verify the identity of users based on authentication performed by an OpenID Connect provider. OpenID Connect combines identity verification with OAuth's authorization capabilities, making it suitable for single sign-on (SSO) scenarios.