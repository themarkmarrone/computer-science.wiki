# OAuth and OpenId

OAuth/OAuth2 and OpenID are popular forms of authorization and authentication, respectively. They are used to implement [social login](https://en.wikipedia.org/wiki/Social_login), which is a form of [single sign-on](https://en.wikipedia.org/wiki/Single_sign-on) (SSO) using existing information from a social networking service such as Facebook, Twitter, or Google, to sign in to a third-party website instead of creating a new login account specifically for that website.

This type of authentication and authorization can be used when you need to have highly-secure authentication. Some of these providers have more than enough resources to invest in the authentication itself. Leveraging such battle-tested authentication systems can ultimately make your application more secure.

This method is often coupled with session-based auth.

OAuth 2.0 was originally developed as a way of sharing access to specific data between applications. It works by defining a series of interactions between three distinct parties, namely a client application, a resource owner, and the OAuth service provider.

- **Client application** - The website or web application that wants to access the user's data.
- **Resource owner** - The user whose data the client application wants to access.
- **OAuth service provide**r - The website or application that controls the user's data and access to it. They support OAuth by providing an API for interacting with both an authorization server and a resource server.

##OAuth authentication

Although not originally intended for this purpose, OAuth has evolved into a means of authenticating users as well.

1. The user chooses the option to log in with their social media account. The client application then uses the social media site's OAuth service to request access to some data that it can use to identify the user. This could be the email address that is registered with their account, for example.
2. After receiving an access token, the client application requests this data from the resource server, typically from a dedicated /userinfo endpoint.
3. Once it has received the data, the client application uses it in place of a username to log the user in. The access token that it received from the authorization server is often used instead of a traditional password.

## Vulnerabilities

OAuth authentication vulnerabilities arise partly because the OAuth specification is relatively vague and flexible by design. It includes many configuration settings that are necessary for keeping users' data secure.

### Vulnerabilities in the client application

- Improper implementation of the implicit grant type LABS
- Flawed CSRF protection LABS

### Vulnerabilities in the OAuth service

- Leaking authorization codes and access tokens LABS
- Flawed scope validation
- Unverified user registration

## Preventing vulnerabilities for OAuth service providers

- Require client applications to register a whitelist of valid redirect_uris. Wherever possible, use strict byte-for-byte comparison to validate the URI in any incoming requests. Only allow complete and exact matches rather than using pattern matching. This prevents attackers from accessing other pages on the whitelisted domains.
- Enforce the use of the state parameter. Its value should also be bound to the user's session by including some unguessable, session-specific data, such as a hash containing the session cookie. This helps protect users against CSRF-like attacks. It also makes it much more difficult for an attacker to use any stolen authorization codes.
- On the resource server, make sure you verify that the access token was issued to the same client_id that is making the request. You should also check the scope being requested to make sure that this matches the scope for which the token was originally granted.

## Preventing vulnerabilities for OAuth client applications

- Make sure you fully understand the details of how OAuth works before implementing it. Many vulnerabilities are caused by a simple lack of understanding of what exactly is happening at each stage and how this can potentially be exploited.
- Use the state parameter even though it is not mandatory.
- Send a redirect_uri parameter not only to the /authorization endpoint but also to the /token endpoint.
- When developing mobile or native desktop OAuth client applications, it is often not possible to keep the client_secret private. In these situations, the PKCE (RFC7638) mechanism may be used to provide additional protection against access code interception or leakage.
- If you use the OpenID Connect id_token, make sure it is properly validated according to the JSON Web Signature, JSON Web Encryption, and OpenID specifications.
- Be careful with authorization codes - they may be leaked via Referer headers when external images, scripts, or CSS content is loaded. It is also important to not include them in the dynamically generated JavaScript files as they may be executed from external domains via <script> tags.

## OAuth1 vs OAuth2

![OAuth1 vs OAuth2](https://miro.medium.com/v2/resize:fit:720/format:webp/1*QwmgsyHtUIOylhH1yOK0MQ.png)

OAuth 2.0 is a completely new protocol, and this release is not backwards-compatible with OAuth 1.0

OAuth 1.0 is not browser based. e.g a OAuth 1.0 desktop application or mobile app direct the user to open their browser to the desired service, where user need to authenticate with the service, and copy the token from the service back to the application. This creates a bad user experience. With OAuth 2.0, there are now new ways for an application to get authorization for a user.

OAuth 1.0 requires the cryptographic requirements of the protocol. The complexity of OAuth 1.0 signatures was a major pain point for anyone coming from the simplicity of username/password authentication. The evelopers used to be able to quickly write twitter scripts to do useful things by using just their username and password. With OAuth 1.0 the developers were forced to find, install, and configure libraries in order to make requests to the Twitter API since it requires cryptographic signing of each request. With the introduction of OAuth 2.0 Bearer tokens, it is again possible to quickly make API calls from a cURL command. The access token is used instead of a username and password.

OAuth 2.0 signatures are much less complicated than OAuth 1.0, because there are no special parsing, sorting, or encoding.

OAuth 1.0 mandates that the client must generate a signature on every API call to the server resource using the token secret. On the receiving end, the server must regenerate the same signature, and the client will be given access only if both the signatures match. OAuth 2.0 requires neither the client nor the server to generate any signature for securing the messages. Security is enforced via the use of TLS/SSL (HTTPS) for all communication. OAuth 2.0 signatures are not required for the actual API calls once the token has been generated. It has only one security token.

Access tokens of OAuth 2.0 are ‘short-lived’. Typically, access tokens of OAuth 1.0 could be stored for a year or more (FYI, Twitter never let them expire). In OAuth 2.0 we have a refresh token from which we can get the expired access token, rather than have the user re-authorize your application.

OAuth 2.0 clearly defines the roles for all parties involved in the communication. There are four roles, (client, authorization server, resource server, and resource owner,) OAuth 1.0 uses a different set of terms for these roles. The OAuth 2.0 ‘client’ is known as the ‘consumer’, the ‘resource owner’ is known simply as the ‘user’, and the ‘resource server’ is known as the ‘service provider’. OAuth 1.0 also does not explicitly separate the roles of resource server and authorization server.

## OpenId Connect

OpenID Connect (OIDC) is an identity layer built on top of the OAuth 2.0 framework. It allows third-party applications to verify the identity of the end-user and to obtain basic user profile information. OIDC uses JSON web tokens (JWTs), which you can obtain using flows conforming to the OAuth 2.0 specifications.

### OpenID vs. OAuth2

While OAuth 2.0 is about resource access and sharing, OIDC is about user authentication. Its purpose is to give you one login for multiple sites. Each time you need to log in to a website using OIDC, you are redirected to your OpenID site where you log in, and then taken back to the website. For example, if you chose to sign in to Auth0 using your Google account then you used OIDC. Once you successfully authenticate with Google and authorize Auth0 to access your information, Google sends information back to Auth0 about the user and the authentication performed. This information is returned in a JWT. You'll receive an access token and if requested, an ID token.

## ***Links***
- [OAuth 2.0 authentication vulnerabilities](https://portswigger.net/web-security/oauth)