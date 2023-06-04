# Cross Origin Resource Sharing (CORS)

## Same-Origin Policy
The same-origin policy is a security mechanism that generally restricts how a script (javaScript) on some web page (one origin) can interact with a different web page (another origin).

The origin is a combination of a protocol, host and port of a web-page URL. The same-origin means: identical protocol (e.g., https), identical host (e.g. mail.google.com), and identical port (e.g. 80).

The same-origin policy is oriented mostly against embedding legal web pages into criminals' web pages, making fake banking sites, for example. Legal sites may be totally mocked (e.g., via iframe) or some of their functionality may be borrowed with help of hidden elements, like buttons, forms.

The same-origin policy doesn't prevent embedding cross-origin scripts, images, forms, iframes. It only will be forbidden by default for any script on a web page to read any cross-origin resources such as iframe (data from it), image (loading to a canvas or background) and to make requests to cross-origin APIs.

The protection of something like malicious image src attribute is not a same-origin policy business. It's up to [Content Security Policy](https://github.com/themarkmarrone/computer-science/wiki/CSP).

## _Links_
- [Same-origin policy (SOP)](https://portswigger.net/web-security/cors/same-origin-policy)