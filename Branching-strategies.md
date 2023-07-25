# Branching strategies (workflows)

## Centralized workflow

A centralized workflow involves every contributor committing to the main branch without using any other branch. This strategy works well for small teams, because team members can communicate so that multiple developers aren't contributing to the same piece of code simultaneously.

Centralized workflow can be seamless
- Small team that is not familiar with Git
- Hackathon
- Team worked with VCS without branches

<img width="400" alt="Central Repository" src="https://github.com/themarkmarrone/computer-science/assets/18613713/cb79b416-1803-4e93-a00d-dfe644e298c0">

## Trunk/Mainline based flow / Release Flow / One Flow

Branch is created for a release, but only release engineers commit to the release branches. They may also cherry-pick individual commits from the mainline to the release branch if there is a desire to do so, for example in case of a bugfix. This branching model requires a lot of discipline, because a faulty commit almost instantly affects other developers. To maintain the mainline in a constantly healthy state, automatic pre-commit verifications and code reviews are frequently used. The state of the mainline codebase is generally monitored by a dedicated machine.

<img width="600" alt="TrunkBased_flow" src="https://github.com/themarkmarrone/computer-science/assets/18613713/65d8533f-8eed-4748-8d33-a46f70f8a880">

## Feature Branch Workflow (Github flow)

The core idea behind the Feature Branch Workflow is that all feature development should take place in a dedicated branch instead of the main branch. This encapsulation makes it easy for multiple developers to work on a particular feature without disturbing the main codebase.

The Git Feature Branch Workflow is a composable workflow that can be leveraged by other high-level Git workflows.

<img width="400" alt="FeatureBranch_flow" src="https://github.com/themarkmarrone/computer-science/assets/18613713/8a01372b-32c5-4049-98c5-63e241e3a856">

### Advantages

- it is friendly for the Continuous Delivery and Continuous Integration
- A simpler alternative to Git Flow
- It is ideal when it needs to maintain single version in production

### Disadvantages

- The production code can become unstable most easily
- Are not adequate when it needs the release plans
- It doesn’t resolve anything about deploy, environments, releases, and issues
- It isn’t recommended when multiple versions in production are needed

## Git Flow

It assigns very specific roles to different branches and defines how and when they should interact. In addition to feature branches, it uses individual branches for preparing, maintaining, and recording releases.
It contains Feature Branch flow.

<img width="600" alt="Git flow" src="https://github.com/themarkmarrone/computer-science/assets/18613713/ec5d40be-ae04-4425-a9ec-83790afd72aa">

### Advantages

- Ensures a clean state of branches at any given moment in the life cycle of project
- The branches naming follows a systematic pattern making it easier to comprehend
- [It has extensions](https://github.com/nvie/gitflow) and support on most used git tools
- It is ideal when there it needs to be multiple version in production

### Disadvantages

- The Git history becomes unreadable
- The master/develop split is considered redundant and makes the Continuous Delivery and the Continuous Integration harder
- It isn’t recommended when it need to maintain single version in production

## GitHub flow

In reaction to Git flow a simpler alternative was detailed, called GitHub flow. This flow has only feature branches and a master branch. Anything in the master branch is deployable, so to work on something new, create a descriptively named branch. When it's ready, you create a merge or pull request. After someone else has reviewed and signed off on the feature, it deployed, got feedback, and merged into master.

It contains Feature Branch flow.

<img width="400" alt="GitHub_flow" src="https://github.com/themarkmarrone/computer-science/assets/18613713/5b284538-5f95-48f8-bc80-6472f605cc83">

### Advantages

- it is friendly for the Continuous Delivery and Continuous Integration
- A simpler alternative to Git Flow
- It is ideal when it needs to maintain single version in production

### Disadvantages

- The production code can become unstable most easily
- Are not adequate when it needs the release plans
- It doesn’t resolve anything about deploy, environments, releases, and issues
- It isn’t recommended when multiple versions in production are needed

## GitLab flow

The GitLab flow suggests creating environment branches like staging and production. When someone wants to deploy to staging they create a merge request from the master branch to the pre-production branch. And going live with code happens by merging the staging branch into the production branch. This workflow, where commits only flow downstream, ensures that everything has been tested on all environments.

<img width="400" alt="GitLab_flow" src="https://github.com/themarkmarrone/computer-science/assets/18613713/9eedf808-d97d-4fa6-b59c-6fec92d8bf81">

### Advantages

- It defines how to make the Continuous Integration and Continuous Delivery
- The git history will be cleaner, less messy and more readable (see [why devs prefers squash and merge, instead of only merging, on this article](https://softwareengineering.stackexchange.com/questions/263164/why-squash-git-commits-for-pull-requests))
- It is ideal when it needs to single version in production

### Disadvantages

- It is more complex that the GitHub Flow
- It can become complex as Git Flow when it needs to maintain multiple version in production

## Forking Workflow

The Forking Workflow is fundamentally different than other popular Git workflows. Instead of using a single server-side repository to act as the “central” codebase, it gives every developer their own server-side repository. The Forking Workflow is most often seen in public open source projects.

1. A developer 'forks' an 'official' server-side repository. This creates their own server-side copy.
2. The new server-side copy is cloned to their local system.
3. A Git remote path for the 'official' repository is added to the local clone.
4. A new local feature branch is created.
5. The developer makes changes on the new branch.
6. New commits are created for the changes.
7. The branch gets pushed to the developer's own server-side copy.
8. The developer opens a pull request from the new branch to the 'official' repository.
9. The pull request gets approved for merge and is merged into the original server-side repository

## Integration-Manager Workflow

Because Git allows you to have multiple remote repositories, it’s possible to have a workflow where each developer has write access to their own public repository and read access to everyone else’s. This scenario often includes a canonical repository that represents the “official” project. To contribute to that project, you create your own public clone of the project and push your changes to it. Then, you can send a request to the maintainer of the main project to pull in your changes. The maintainer can then add your repository as a remote, test your changes locally, merge them into their branch, and push back to their repository.

1. The project maintainer pushes to their public repository.
2. A contributor clones that repository and makes changes.
3. The contributor pushes to their own public copy.
4. The contributor sends the maintainer an email asking them to pull changes.
5. The maintainer adds the contributor’s repository as a remote and merges locally.
6. The maintainer pushes merged changes to the main repository.

<img width="400" alt="integration-manager_flow" src="https://github.com/themarkmarrone/computer-science/assets/18613713/38b99cec-6d7d-41b6-84dd-2b1d5202c838">

## Dictator and Lieutenants Workflow

This is a variant of a multiple-repository workflow. It’s generally used by huge projects with hundreds of collaborators; one famous example is the Linux kernel. Various integration managers are in charge of certain parts of the repository; they’re called lieutenants. All the lieutenants have one integration manager known as the benevolent dictator. The benevolent dictator pushes from their directory to a reference repository from which all the collaborators need to pull.

1. Regular developers work on their topic branch and rebase their work on top of `master`. The `master` branch is that of the reference repository to which the dictator pushes.
2. Lieutenants merge the developers' topic branches into their `master` branch.
3. The dictator merges the lieutenants' `master` branches into the dictator’s `master` branch.
4. Finally, the dictator pushes that `master` branch to the reference repository so the other developers can rebase on it.

<img width="400" alt="-benevolent-dictator_flow" src="https://github.com/themarkmarrone/computer-science/assets/18613713/6f31cebd-70fa-4488-a963-0e4444201427">

## _Links_
- [Git Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)
- [Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow#:~:text=The%20overall%20flow%20of%20Gitflow,branch%20is%20created%20from%20master&text=When%20a%20feature%20is%20complete%20it%20is%20merged%20into%20the,branch%20is%20created%20from%20master)
- [Understanding the GitHub flow](https://guides.github.com/introduction/flow/)
- [Forking Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow)
- [4-branching-workflows-for-git](https://medium.com/@patrickporto/4-branching-workflows-for-git-30d0aaee7bf)