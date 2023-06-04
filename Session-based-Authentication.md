# Session-based Authentication

With session-based auth (or session cookie auth or cookie-based auth), the user's state is stored on the server. It does not require the user to provide a username or a password with each request. Instead, after logging in, the server validates the credentials. If valid, it generates a session, stores it in a session store, and then sends the session ID back to the browser. The browser stores the session ID as a cookie, which gets sent anytime a request is made to the server.

Session-based auth is stateful. Each time a client requests the server, the server must locate the session in memory in order to tie the session ID back to the associated user.

## Flow
![Session-based auth flow](https://testdriven.io/static/images/blog/web-authentication-methods/session_auth.png)

- ***User authentication***: When a user provides their credentials (such as username and password) to log in, the server verifies the credentials and authenticates the user.

- ***Session creation***: Upon successful authentication, the server creates a session for the user. A session typically includes information about the user, such as their user ID or username, and any relevant session data or user-specific settings.

- ***Session identifier***: The server generates a unique session identifier (often in the form of a session ID or token) associated with the created session. This session identifier is sent back to the client, typically as a cookie, or can be included in the response body or as a part of the URL.

- ***Client-side storage***: The client (usually a web browser) stores the session identifier, typically as a cookie. The cookie is automatically included in subsequent requests to the server, allowing the server to identify and associate the request with the corresponding session.

- ***Server-side validation***: When the client sends a request, the server retrieves the session identifier from the request. The server validates the session identifier and checks if it corresponds to an active session. This typically involves looking up the session data associated with the session identifier on the server-side.

- ***Access control***: Based on the session validation, the server determines if the user is authenticated and authorized to access the requested resources. If the session is valid, the server grants access to the protected resources and processes the request accordingly.

- ***Session expiration and cleanup***: Sessions typically have an expiration time to ensure that inactive sessions are eventually invalidated. The server may also have mechanisms to clean up expired sessions and release associated resources.

## Benefits:

- ***Server-side control***: Session data is stored on the server-side, providing more control and security over user authentication and session management.

- ***Flexibility***: Session data can include additional user-specific information or settings that can be easily accessed and utilized during the user's session.

- ***Session management***: Session-based authentication allows for features like session timeouts, session invalidation, and user session tracking.

## Some considerations and challenges with session-based authentication:

- ***Server-side storage***: Storing session data on the server-side requires memory or persistent storage, potentially impacting scalability and resource utilization.

- ***Session management overhead***: Tracking and managing sessions can introduce complexity, especially in distributed or load-balanced environments.

- ***Statefulness***: Sessions rely on maintaining server-side state, which can limit scalability and complicate system design.

- ***Cross-domain considerations***: Sharing sessions across multiple domains or implementing single sign-on (SSO) may require additional mechanisms like cross-domain cookies or token-based approaches.

- ***Vulnerable to CSRF attacks***. Read more about [CSRF](https://github.com/themarkmarrone/computer-science/wiki/CSRF)