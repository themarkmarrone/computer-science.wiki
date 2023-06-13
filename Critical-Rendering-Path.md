# Critical Rendering Path

The Critical Rendering Path is the sequence of steps the browser goes through to convert the HTML, CSS, and JavaScript into pixels on the screen. Optimizing the critical render path improves render performance. The critical rendering path includes the [Document Object Model](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model) (DOM), [CSS Object Model](https://developer.mozilla.org/en-US/docs/Web/API/CSS_Object_Model) (CSSOM), render tree and layout.

## The render process

1. Browser requests and downloads HTML, parses it and builds **DOM (Document Object Model)**. The first response packet will be 14Kb (each next will be doubled until a predetermined threshold is reached, or congestion is experienced). It parses the HTML from top to bottom and left to right. The parsing process involves:
   - reading bytes from a stream
   - converting bytes to characters
   - characters to tokens (consider them as tags)
   - tokens to nodes (JS objects)
   - nodes to DOM (linking nodes to become a tree)
In short: `Bytes → characters → tokens → nodes → object model`

2. Whenever browser discovers links to CSS during the parsing of HTML page it requests and downloads this CSS, parses it and builds **CSSOM (CSS Object Model)** the same way as with an HTML: `Bytes → characters → tokens → nodes → object model`. The CSSOM contains all the information on how to style the DOM. CSSOM is similar to the DOM, but different. While the DOM construction is incremental, CSSOM is not. CSS is render blocking: the browser blocks page rendering until it receives and processes all the CSS. CSS is render blocking because rules can be overwritten, so the content can't be rendered until the CSSOM is complete.

3. Other processes:
   - **JavaScript compilation** (JavaScript is interpreted, compiled, parsed and executed)
   - Building the Accessibility Tree
   - Other assets are downloading. They may be blocking (as fonts in some cases) or non-blocking

4. Combining the DOM and CSSOM into a **Render tree** (or **style tree**). When the parser finds non-blocking resources, such as an image, the browser will request those resources and continue parsing. Parsing can continue when a CSS file is encountered, but <script> tags—particularly those without an [async](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function) or defer attribute—block rendering, and pause the parsing of HTML. Though the browser's preload scanner hastens this process, excessive scripts can still be a significant bottleneck. The render tree only captures visible content. The head section (generally) doesn't contain any visible information, and is therefore not included in the render tree. If there's a display: none; set on an element, neither it, nor any of its descendants, are in the render tree.

5. **Layout/Reflow** is a process of calculation of the size and position of every object on the page. The fourth step in the critical rendering path is running layout on the render tree to compute the geometry of each node. Layout is the process by which the width, height, and location of all the nodes in the render tree are determined, plus the determination of the size and position of each object on the page. Reflow is any subsequent size and position determination of any part of the page or the entire document.

6. **Paint** is a rasterization phase with drawing pixels to the display. The last step in the critical rendering path is painting the individual nodes to the screen, the first occurrence of which is called the [first meaningful paint](https://developer.mozilla.org/en-US/docs/Glossary/First_meaningful_paint). In the painting or rasterization phase, the browser converts each box calculated in the layout phase to actual pixels on the screen. Painting involves drawing every visual part of an element to the screen, including text, colors, borders, shadows, and replaced elements like buttons and images. The browser needs to do this super quickly.

7. **Compositing** of different layers (e.g., GPU layers) overlapping each other. When sections of the document are drawn in different layers, overlapping each other, compositing is necessary to ensure they are drawn to the screen in the right order and the content is rendered correctly.

## Critical resources

Critical resources are resources that could block rendering (DOM construction): HTML, CSS, JS, sometimes fonts.

- Critical resources number - the number of initial rendering blocking resources.
- Critical bytes number - the number of given bytes.
- Critical path length - the number of roundtrips.

## Ways to improve initial rendering performance

1. Minimize critical resources number.
   - inlining resources
2. Minimize critical bytes number.
   - splitting and deferring
   - compressing
   - minifying
   - excluding useless
3. Minimize critical path length.
   - unifying
   - avoiding usage of outer domains
   - usage of HTTP2

## Resource specific optimization approaches

- HTML
   - minify
   - compress
- CSS
   - minify
   - compress
   - split and use queries (print, screen)
   - place as high as possible
   - exclude not used
   - inline
- JS
   - minify
   - compress
   - split and delay loading with async/defer
   - async - may happen after DOMContentLoaded, execute in any order
   - defer - wait until DOMContentLoaded happens, then execute in order of their defining
   - place not deferred scripts at the bottom of the page if it's not important for them to be higher (e.g., analytics)
   - inline
- Fonts
   - use `@font-face { display: fallback }` (there can be another value than 'fallback') or JS FontFace API
   - use only necessary (regular, italic, ...), exclude extra symbols (e.g. national or special unicode)
   - download from the own domain

## Preloading of resources with <Link rel="..." />

- preload
   - useful for resources required almost immediately, might be implemented either as a 'push' or as a 'preload' itself (on a server)
   - mandatory for a browser
   - don't execute scripts, apply CSS, etc.
- prefetch
   - useful for anything that can be downloaded later
   - optional for a browser
   - don't execute scripts, apply CSS, etc.
- preconnect
   - establish a connection to reduce the number of roundtrips
   - optional for a browser
- dns-prefetch
   - is exactly the thing it sounds as (is a part of 'preconnect')
   - optional for a browser
- prerender
   - downloads URL and renders it
   - optional for a browser

## Ways to preload resources

1. with `<Link rel="..." />`
2. via Link HTTP header `Link: </css/style.css>; rel="preload"; as="style"`
3. using Webpack `import(_/* webpackPreload: true */_ "CriticalChunk")`

## Priorities

Browser calculates them watching something like <link rel="preload" as css ...>

- highest
- high
- medium
- low
- lowest
- idle

## _Links_

- [Critical rendering path](https://developer.mozilla.org/en-US/docs/Web/Performance/Critical_rendering_path)
- [How browsers work](https://developer.mozilla.org/en-US/docs/Web/Performance/How_browsers_work)
- [Critical rendering path - Crash course on web performance (Fluent 2013)](https://www.youtube.com/watch?v=PkOBnYxqj3k)