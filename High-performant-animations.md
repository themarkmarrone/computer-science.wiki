# High performant animations

## Animations

1. JavaScript
   - Use `requestAnimationFrame()` to control animations
   - Use `requestIdleCallback()` to serve background work without impacting latency-critical events as animation and input response
2. CSS
   - Animate only CSS properties that don't trigger layout:
      - `transform: translate()`
      - `transform: rotate()`
      - `transform: scale()`
      - `opacity`
   - For reasonable optimization use `will-change`
3. Web Animations API
   - It is one of the most performant ways to animate on the Web

## _Links_
- [Animations and performance](https://web.dev/animations-and-performance/)
- [Rendering performance](https://web.dev/rendering-performance/)