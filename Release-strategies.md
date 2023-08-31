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

### Pros:

The benefits of a rolling deployment are that it is relatively simple to roll back, less risky than a basic deployment, and the implementation is simple. 

### Cons:

Since nodes are updated in batches, rolling deployments require services to support both new and old versions of an artifact. Verification of an application deployment at every incremental change also makes this deployment slow.

## Blue-green deployment

Also Red-Black or A/B Deployment. In this method, two identical production environments work in parallel. Once the new version has been deployed to the one of the production environments we switch the router/balancer to it.

<img src="https://github.com/themarkmarrone/computer-science/assets/18613713/71a1dfa0-3ea9-4ae4-96d0-a28f694d7417" alt="rolling" width="600">

### Pros:

One of the benefits of the blue-green deployment is that it is simple, fast, well-understood, and easy to implement. Rollback is also straightforward, because you can simply flip traffic back to the old environment in case of any issues. Blue-green deployments are therefore not as risky compared to other deployment strategies.

### Cons:

Cost is a drawback to blue-green deployments. Replicating a production environment can be complex and expensive, especially when working with microservices. Quality assurance and user acceptance testing may not identify all of the anomalies or regressions either, and so shifting all user traffic at once can present risks. An outage or issue could also have a wide-scale business impact before a rollback is triggered, and depending on the implementation, in-flight user transactions may be lost when the shift in traffic is made.

## Canary deployment

It's combined blue-green and phased (rolling) deployments. We deploy the new application on small part of the infrastructure and route a small group of users to it.

<img src="https://github.com/themarkmarrone/computer-science/assets/18613713/fd25986c-840b-4662-89aa-19900aa0aa62" alt="rolling" width="600">

### Pros:

Canary deployments allow organizations to test in production with real users and use cases and compare different service versions side by side. It’s cheaper than a blue-green deployment because it does not require two production environments. And finally, it is fast and safe to trigger a rollback to a previous version of an application.

### Cons:

Drawbacks to canary deployments involve testing in production and the implementations needed. Scripting a canary release can be complex: manual verification or testing can take time, and the required monitoring and instrumentation for testing in production may involve additional research.

## A/B Testing

In A/B testing, different versions of the same service run simultaneously as “experiments” in the same environment for a period of time. Experiments are either controlled by feature flags toggling, A/B testing tools, or through distinct service deployments. It is the experiment owner’s responsibility to define how user traffic is routed to each experiment and version of an application. Commonly, user traffic is routed based on specific rules or user demographics to perform measurements and comparisons between service versions. Target environments can then be updated with the optimal service version.

The biggest difference between A/B testing and other deployment strategies is that A/B testing is primarily focused on experimentation and exploration. While other deployment strategies deploy many versions of a service to an environment with the immediate goal of updating all nodes with a specific version, A/B testing is about testing multiple ideas vs. deploying one specific tested idea.

### Pros:
A/B testing is a standard, easy, and cheap method for testing new features in production. And luckily, there are many tools that exist today to help enable A/B testing.

### Cons:
The drawbacks to A/B testing involve the experimental nature of its use case. Experiments and tests can sometimes break the application, service, or user experience. Finally, scripting or automating AB tests can also be complex

## _Links_
- [Intro to deployment strategies: blue-green, canary, and more](https://dev.to/mostlyjason/intro-to-deployment-strategies-blue-green-canary-and-more-3a3)
- [deployment-strategies](https://www.harness.io/blog/blue-green-canary-deployment-strategies)