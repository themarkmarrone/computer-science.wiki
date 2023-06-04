# Auth types

## Authentication vs Authorization
Authentication is the process of verifying the credentials of a user or device attempting to access a restricted system. Authorization, meanwhile, is the process of verifying whether the user or device is allowed to perform certain tasks on the given system.

Put simply:

- Authentication: _Who are you?_
- Authorization: _What can you do?_
Authentication comes before authorization. That is, a user must be valid before they are granted access to resources based on their authorization level. The most common way of authenticating a user is via username and password. Once authenticated, different roles such as admin, moderator, etc. are assigned to them which grants them special privileges to the system.

In the context of web applications and APIs, authentication refers to the process of verifying the identity of users or clients before granting them access to protected resources. 

## Common authentication types used in web development:

- [***Basic Authentication***](https://github.com/themarkmarrone/computer-science/wiki/Basic-Authentication): Basic Authentication is a simple authentication scheme where the client sends the username and password in plain text as part of the HTTP headers. While easy to implement, it lacks security as the credentials are transmitted without encryption.

- [***Digest Authentication***](https://github.com/themarkmarrone/computer-science/wiki/Digest-Access-Authentication): Digest Authentication is an improvement over Basic Authentication that addresses the security shortcomings. It uses a challenge-response mechanism where the server sends a nonce (a unique value) to the client, which combines it with the username, password, and other request details to create a hash. This hash is sent back to the server for verification.

- [***Session-based Authentication***](https://github.com/themarkmarrone/computer-science/wiki/Session-Based-Authentication): It involves creating a session for each authenticated user on the server and using session identifiers to track and maintain the user's authenticated state.

- [***Token-based Authentication***](https://github.com/themarkmarrone/computer-science/wiki/Token-Based-Authentication): Token-based authentication involves issuing a token to the client upon successful login or authentication. The client includes this token in subsequent requests to access protected resources. The server validates the token to determine the client's identity and permissions. This approach is stateless as the server does not need to store session information.

- [***OAuth and OpenID***](https://github.com/themarkmarrone/computer-science/wiki/OAuth): OAuth is an open standard for authorization, commonly used for granting third-party applications access to user data on behalf of the user. OAuth enables users to authenticate with their credentials on a service (known as the identity provider) and authorize another application (known as the client) to access their data on the service.

## Cookies

An HTTP cookie is a piece of data a server sends with specific headers to a browser. The browser then uses it when communicating back to the server.

Cookies can be used in conjunction with various authentication mechanisms, such as:

* [**Session-based authentication**](https://github.com/themarkmarrone/computer-science/wiki/Session-Based-Authentication): The server creates a session for the authenticated user and associates a session identifier with that session. The session identifier is stored in a cookie on the client-side. The server uses the session identifier to retrieve the user's session data and authenticate the user on subsequent requests.

* [**Token-based authentication**](https://github.com/themarkmarrone/computer-science/wiki/Token-Based-Authentication): Similar to JWT, tokens can be stored in cookies. The server generates a token upon successful authentication and sends it to the client as a cookie. The client includes the token in subsequent requests, and the server validates the token to authenticate and authorize the user.

Cookies are mainly used for three purposes
* **Session management**. Logins, shopping carts, game scores, or anything else the server should remember
* **Personalization**. User preferences, themes, and other settings
* **Tracking**. Recording and analyzing user behavior
Cookies today aren't indeed to be used as storage. For this purpose, there are Web Storage API (localStorage and sessionStorage) and IndexedDB.

### Usage
Cookies are pretty simple in usage.

Server sets cookie with one or more Set-Cookie headers.
Browser stores cookie and provide future requests to the same server with Cookie header containing this cookie, until it expires.

### Set-cookie attributes

- **Expires**=`<date>`
- **Max-Age**=`<number-of-seconds>` (has precedence over Expires)
- **Domain**=`<domain-value>`
- **Path**=`<path-value>`
- **Secure** - only for https: requests (except on localhost)
- **HttpOnly** - with no access for the client's JavaScript to this cookie
- **SameSite** - controls whether a cookie is sent with cross-origin requests
- **Strict** - a cookie is sent only for the same-site requests
- **Lax** - default, is sent when a user is navigating to the origin site from an external site and isn't sent for other cross-origin requests
- **None** - a cookie is sent for both same-site and cross-origin requests, only works with the Secure attribute

## _Links_
[Web Authentication Methods Compared](https://testdriven.io/blog/web-authentication-methods/)