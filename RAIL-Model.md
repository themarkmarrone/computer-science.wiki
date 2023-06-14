# RAIL Model

The RAIL model is a user-centric performance model introduced by Google. It provides a framework for measuring and optimizing the performance of web applications. RAIL stands for:

1. **Response**: The goal is to respond to user interactions within 100 milliseconds. This includes processing user input, updating the UI, and providing immediate feedback to the user.

2. **Animation**: Aim to achieve a frame rate of 60 frames per second (FPS) to ensure smooth and visually pleasing animations. Each frame should be rendered within a 16-millisecond budget.

3. **Idle**: Utilize idle time to perform non-essential tasks, such as prefetching and caching data, pre-rendering content, and optimizing resources. Idle time is the period when the main thread is not busy with critical tasks.

4. **Load**: Focus on optimizing the loading and initial rendering of the page. Aim to deliver the primary content and make it interactive within 1-5 seconds, depending on the complexity of the page and the user's network conditions.

<html>
<body>
<!--StartFragment--><br class="Apple-interchange-newline">

0 to 16 ms | Users are exceptionally good at tracking motion, and they dislike it when animations aren't smooth. They perceive animations as smooth so long as 60 new frames are rendered every second. That's 16 ms per frame, including the time it takes for the browser to paint the new frame to the screen, leaving an app about 10 ms to produce a frame.
-- | --
0 to 100 ms | Respond to user actions within this time window and users feel like the result is immediate. Any longer, and the connection between action and reaction is broken.
100 to 1000 ms | Within this window, things feel part of a natural and continuous progression of tasks. For most users on the web, loading pages or changing views represents a task.
1000 ms or more | Beyond 1000 milliseconds (1 second), users lose focus on the task they are performing.
10000 ms or more | Beyond 10000 milliseconds (10 seconds), users are frustrated and are likely to abandon tasks. They may or may not come back later.

<!--EndFragment-->
</body>
</html>

## Goals and guidelines
In the context of RAIL, the terms goals and guidelines have specific meanings:

**Goals**. Key performance metrics related to user experience. For example, tap to paint in under 100 milliseconds. Since human perception is relatively constant, these goals are unlikely to change any time soon.

**Guidelines**. Recommendations that help you achieve goals. These may be specific to current hardware and network connection conditions, and therefore may change over time.

## Response: process events in under 50ms
**Goal**: Complete a transition initiated by user input within 100 ms, so users feel like the interactions are instantaneous.

**Guidelines**:

- To ensure a visible response within 100 ms, process user input events within 50 ms. This applies to most inputs, such as clicking buttons, toggling form controls, or starting animations. This does not apply to touch drags or scrolls.

- Though it may sound counterintuitive, it's not always the right call to respond to user input immediately. You can use this 100 ms window to do other expensive work, but be careful not to block the user. If possible, do work in the background.

- For actions that take longer than 50 ms to complete, always provide feedback.

## Animation: produce a frame in 10 ms

**Goals**:

- Produce each frame in an animation in 10 ms or less. Technically, the maximum budget for each frame is 16 ms (1000 ms / 60 frames per second ≈ 16 ms), but browsers need about 6 ms to render each frame, hence the guideline of 10 ms per frame.

- Aim for visual smoothness. Users notice when frame rates vary.

**Guidelines**:

- In high pressure points like animations, the key is to do nothing where you can, and the absolute minimum where you can't. Whenever possible, make use of the 100 ms response to pre-calculate expensive work so that you maximize your chances of hitting 60 fps.

- See [Rendering Performance](https://web.dev/rendering-performance/) for various animation optimization strategies.

## Idle: maximize idle time
**Goal**: Maximize idle time to increase the odds that the page responds to user input within 50 ms.

**Guidelines**:

- Use idle time to complete deferred work. For example, for the initial page load, load as little data as possible, then use [idle time](https://developer.mozilla.org/docs/Web/API/Window/requestIdleCallback) to load the rest.

- Perform work during idle time in 50 ms or less. Any longer, and you risk interfering with the app's ability to respond to user input within 50 ms.

- If a user interacts with a page during idle time work, the user interaction should always take the highest priority and interrupt the idle time work.

## Load: deliver content and become interactive in under 5 seconds

When pages load slowly, user attention wanders, and users perceive the task as broken. Sites that load quickly have [longer average sessions, lower bounce rates, and higher ad viewability](https://www.thinkwithgoogle.com/intl/en-154/insights-inspiration/research-data/need-mobile-speed-how-mobile-latency-impacts-publisher-revenue/).

**Goals**:

- Optimize for fast loading performance relative to the device and network capabilities of your users. Currently, a good target for first loads is to load the page and be [interactive](https://web.dev/tti/) in 5 seconds or less on mid-range mobile devices with slow 3G connections.

- For subsequent loads, a good target is to load the page in under 2 seconds.

**Guidelines**:

- Test your load performance on the mobile devices and network connections that are common among your users.

- Keep in mind that although your typical mobile user's device might claim that it's on a 2G, 3G, or 4G connection, in reality the effective connection speed is often significantly slower, due to packet loss and network variance.

- Eliminate render blocking resources.

You don't have to load everything in under 5 seconds to produce the perception of a complete load. Consider lazy loading images, code-splitting JavaScript bundles, and other.

## _Links_
- [RAIL](https://web.dev/i18n/en/rail/)