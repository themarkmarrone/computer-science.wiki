# Release strategies

## Big-bang deployment

All new system is deployed at once immediately replacing the old system. Challengeable for the testing team and hard to rollback.

## Ring deployment

Deployment occurs in several stages, starting from the small group of users, e.g. the developers team (the smallest ring), the next ring is wider, e.g. beta society, and so on till all the users would be involved.

Allows to fix bugs on earlier stages affecting less users.

Easily combined with other strategies.

## Rolling deployment

Rolling, step, or phased deployments. In a rolling deployment, an application’s new version gradually replaces the old one.

<img src="https://user-images.githubusercontent.com/18613713/256301395-a2fe0afa-36bc-4a47-8bd5-9b4950cd86f7.png" alt="rolling" width="600">

## Blue-green deployment

Also Red-Black or A/B Deployment. In this method, two identical production environments work in parallel. Once the new version has been deployed to the one of the production environments we switch the router/balancer to it.

<img src="https://github.com/themarkmarrone/computer-science/assets/18613713/71a1dfa0-3ea9-4ae4-96d0-a28f694d7417" alt="rolling" width="600">

## Canary deployment

It's combined blue-green and phased (rolling) deployments. We deploy the new application on small part of the infrastructure and route a small group of users to it.

<img src="https://github.com/themarkmarrone/computer-science/assets/18613713/fd25986c-840b-4662-89aa-19900aa0aa62" alt="rolling" width="600">

## _Links_
- [Intro to deployment strategies: blue-green, canary, and more](https://dev.to/mostlyjason/intro-to-deployment-strategies-blue-green-canary-and-more-3a3)
- [deployment-strategies](https://www.harness.io/blog/blue-green-canary-deployment-strategies)