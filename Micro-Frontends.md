# Micro Frontends

An architectural style where independently deliverable frontend applications are composed into a greater whole"

## Core Ideas behind Micro Frontends

- ***Be Technology Agnostic***. 
Each team should be able to choose and upgrade their stack without having to coordinate with other teams. [Custom Elements](https://micro-frontends.org/#the-dom-is-the-api) are a great way to hide implementation details while providing a neutral interface to others.
- ***Isolate Team Code***. 
Don’t share a runtime, even if all teams use the same framework. Build independent apps that are self contained. Don’t rely on shared state or global variables.
- ***Establish Team Prefixes***. 
Agree on naming conventions where isolation is not possible yet. Namespace CSS, Events, Local Storage and Cookies to avoid collisions and clarify ownership.
- ***Favor Native Browser Features over Custom APIs***. 
Use [Browser Events for communication](https://micro-frontends.org/#parent-child-communication--dom-modification) instead of building a global PubSub system. If you really have to build a cross team API, try keeping it as simple as possible.
- ***Build a Resilient Site***. 
Your feature should be useful, even if JavaScript failed or hasn’t executed yet. Use [Universal Rendering](https://micro-frontends.org/#serverside-rendering--universal-rendering) and Progressive Enhancement to improve perceived performance.

## Pros

- Smaller, more cohesive, and maintainable codebases
- More scalable organizations with decoupled, autonomous teams
- Incremental upgrades
- Independent deployment

## Cons

- Payload size: Some implementations can lead to duplication of dependencies, increasing the number of bytes our users must download
- Environment differences: The dramatic increase in team autonomy can cause fragmentation in the way your teams work
- Operational and governance complexity

## Integration approaches

### Server-side template composition

The reason we could justifiably call this micro frontends is that we've split up our code in such a way that each piece represents a self-contained domain concept that can be delivered by an independent team. They each have their own deployment pipeline, which allows us to deploy changes to one page without affecting or thinking about any other page.

### Build-time integration

One approach is to publish each micro frontend as a package and have the container application include them all as library dependencies.

This approach means that we have to re-compile and release every single micro frontend in order to release a change to any individual part of the product.

### Run-time integration via iframes

One of the simplest approaches to composing applications together in the browser is the humble iframe.

By their nature, iframes make it easy to build a page out of independent sub-pages. They also offer a good degree of isolation in terms of styling and global variables not interfering with each other.

It can be difficult to build integrations between different parts of the application, so they make routing, history, and deep-linking more complicated, and they present some extra challenges to make your page fully responsive.

### Run-time integration via JavaScript

Each micro frontend is included on the page using a `<script>` tag, and upon load exposes a global function as its entry-point. The container application then determines which micro frontend should be mounted, and calls the relevant function to tell a micro frontend when and where to render itself.
Unlike with build-time integration, we can deploy each of the bundle.js files independently. And unlike with iframes, we have full flexibility to build integrations between our micro frontends however we like.

### Run-time integration via Web Components

One variation to the previous approach is for each micro frontend to define an HTML custom element for the container to instantiate, instead of defining a global function for the container to call.

## Common for all parts things

### Styling

BEM, pre-processor, CSS modules, CSS-in-JS. Use any approach to avoid collisions.

### Shared component libraries

Let the teams create their own components and after a while, some of them could be moved to the library. Keep there dumb components only with a UI (not business) logic. There should be someone dedicated to take care of the library.

### Cross-application communication

It's better to have them communicate as little as possible. You may do it these ways:

1. Custom events allow micro frontends to communicate indirectly.
2. The React model of passing callbacks and data from the container application to the micro frontends.
3. Use the address bar as a communication mechanism.
Avoid having any shared state.

You could implement some form of consumer-driven contracts so that each micro frontend can specify what it requires from other micro frontends.

### Backend communication

One pattern that helps here is the BFF pattern, where each frontend application has a corresponding backend whose purpose is solely to serve the needs of that frontend.

The guiding principle here is that the team building a particular micro frontend shouldn't have to wait for other teams to build things for them. So if every new feature added to a micro frontend also requires backend changes, that's a strong case for a BFF, owned by the same team.

### Testing

The obvious peculiarity is an integration testing of the various micro-frontends with the container application.

Use unit tests to cover low-level business logic and rendering logic, and functional/end-to-end tests just to validate that the page is assembled correctly.

## _Links_
- [Micro Frontends Fowler Article](https://martinfowler.com/articles/micro-frontends.html)