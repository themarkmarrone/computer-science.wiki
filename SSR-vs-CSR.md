# SSR vs CSR

## CSR

**CSR** - With a client-side rendering solution, when the user opens your website, his browser makes a request to the server, and the user gets a response with a single HTML file without any content, loading screen, e.t.c. It’s a blank page until the browser fetches all linked JavaScripts and lets the browser compile everything before rendering the content. If there is some data which needs to be rendered to the page, the client will make a request to the api to take the data and then render it to the page. If the client navigates to a different route, the server will not send the page again, instead, the client will re-render the page according to the route that client requested

### Pros

- Fast render after initial load
- Faster navigation
- Lower server load
- Remarkable for web apps

### Cons

- Slower initial load (blocking resources: CSS, layout, js)
- Unpredictable performance – you never know if your user will open and ‘compile’ your website on a mobile device with a very slow internet connection or not updated browser
- Client-side routing solutions can delay web crawling
- SEO – if you didn't implement correctly
- Some or all content is not included during the first loading

## SSR

**SSR** is not a new concept. It has been used since the first backend solution, like PHP or JAVA. Server-side rendering is a method to render your website. When the user opens your page, his browser makes a request to the server, and the server generates ready to provide HTML. When the request is received on the server-side, it compiles everything. Every time the client navigates to a different route, the server will do the work all over again.

### Pros

- SEO friendly – SSR guarantees your pages are easily indexable by search engines
- Better performance for the user – User will see the content faster
- Social Media Optimization: When people try to post your link on Facebook, Twitter, etc. then a nice preview will show up with the page title, description, and image.
- Shared code with backend node
- User-machine is less busy

### Cons

- TTFB (Time to first byte) is slower; your server has to spend some time preparing HTML for your page instead of sending an almost empty HTML doc with a link to javascript
- The server will be busier, can execute fewer requests per second
- HTML doc will be bigger
- The page is viewable sooner, but it’s not interactive and in the beginning, a user has to wait until react will be done executing
- Full page reload after routes change

## _Links_
- [SSR vs CSR (kb Epam)](https://kb.epam.com/display/EPMCJSCC/SSR+vs+CSR)