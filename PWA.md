# Progressive web app (PWA)

A progressive web app (PWA) is an app that's built using web platform technologies, but that provides a user experience like that of a platform-specific app. Like a website, a PWA can run on multiple platforms and devices from a single codebase. Like a platform-specific app, it can be installed on the device, can operate while offline and in the background, and can integrate with the device and with other installed apps.

## The three app pillars

Progressive Web Apps are web applications that have been designed to be capable, reliable, and installable. These three pillars transform them into an experience that feels like a platform-specific application.

- ***Capable***. Feels like a natural app on the device, with an immersive user experience.
- ***Reliable***. Reliable applications need to be fast and smooth. Reliable applications need to be usable regardless of network connection.
- ***Installable***. Installed Progressive Web Apps run in a standalone window instead of a browser tab. They're launchable from on the user's home screen, dock, taskbar, or shelf. It's possible to search for them on a device and jump between them with the app switcher, making them feel like part of the device they're installed on.

## Technical components of PWAs

- ***The Web App manifest*** — a JSON file — is the first component that gives the progressive its native app interface appearance. With the manifest, a developer can control the way the app is displayed to the user and how it can be launched. The file allows a developer to find a centralized place for the web app’s metadata.
- ***Service Worker*** - supports the offline work mode, background syncs, and push notifications typical for native apps. The service worker is a JavaScript file running separately from the web page/app. 
- ***[Transport Layer Security (TLS)](https://github.com/themarkmarrone/computer-science/wiki/TLS)*** - TLS is the standard of secure and robust data exchange between two applications. The integrity of the data requires serving the website via HTTPS and installing an SSL certificate on a server.

## Architecture
1. Start with a fast web site
2. Add App Shell Caching (App Shell - the group of resources that you need to  render the basic UI of web site):
    - Use service workers
    - Lets the app load immediately
    - Lets the app works even without connection
3. App installation support
    - Use Web App Manifest
    - Lets user install the app
    - Create an icon on the home screen
    - Create an immersive full-screen experience
4. Add platform integration
    - Use the browser's modern API
    - Can add push notifications
    - Can use hardware, sensors
    - Can add payment
    - Can integrate with other native apps

## Features

- Full responsiveness and browser compatibility.
- Connectivity independence (off-line mode).
- Native app-like interface.
- Push notifications.
- Background synchronization.
- Self-updates.
- Safety (HTTPS).
- Discoverability and easy installation.

## Cons
- Limited functionality and increased battery use compared to native apps
- Search traffic losses due to no presence on app stores

## _Links_
-[Progressive Web Apps: Core Features, Architecture, Pros and Cons](https://www.altexsoft.com/blog/engineering/progressive-web-apps/)