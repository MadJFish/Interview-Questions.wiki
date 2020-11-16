Reference: [Patterns for Managing Source Code Branches](https://martinfowler.com/articles/branching-patterns.html#BasePatterns)

# Base Patterns
**Integration**: how multiple developers combine their work into a coherent whole. <br/>
**Path to Production**: manage the route from an integrated code base to a product running in production.

## Source Branching
**branch**: a particular sequence of commits to the code base. <br/>
**head/tip**: the latest commit in that sequence. <br/>
![Series Commits](https://martinfowler.com/articles/branching-patterns/series-commits.png) <br/>
![Split and Merge](https://martinfowler.com/articles/branching-patterns/split-and-merge.png) <br/>
![Branch and Tag](https://martinfowler.com/articles/branching-patterns/branch-and-tag.png) <br/>
**codeline**: a particular sequence of versions of the code base. <br/>
**textual conflict**: conflict when two developers change the same variable/code. <br/>
**semantic conflict**: conflict when two developers change the difference parts of the code, the text merges without a problem, but the system still does not work. <br/>
![Leroy Branch](https://martinfowler.com/articles/branching-patterns/leroy-branch.jpg) <br/>

## Mainline
**mainline**: a special codeline that we consider to be the current state of the team's code. (master / trunck) <br/>
**central repository**: a shared repository that acts as the single point of record for the project and is the origin for most clones. <br/>

## Healthy Branch
**self testing code**: this development practice means that as we write the production code, we also write a comprehensive suite of automated tests so that we can be confident that if these tests pass, then the code contains no bugs. <br/>
**commit suite**: often referred to as "the unit tests", which can run quickly, but still be reasonably comprehensive. <br/>

# Integration Patterns
## Mainline Integration
**Developers integrate their work by pulling from mainline, merging, and - if healthy - pushing back into mainline**
![Mainline Integration Checkout](https://martinfowler.com/articles/branching-patterns/mainline-integration-checkout.png) <br/>
![Other Update](https://martinfowler.com/articles/branching-patterns/mainline-integration-other-update.png) <br/>
![Mainline Integration Pull](https://martinfowler.com/articles/branching-patterns/mainline-integration-pull.png) <br/>
![Mainline Integration Fuse](https://martinfowler.com/articles/branching-patterns/mainline-integration-fuse.png) <br/>
![Mainline Integration Integrate](https://martinfowler.com/articles/branching-patterns/mainline-integration-integrate.png) <br/>

## Feature Branching
**Put all work for a feature on its own branch, integrate into mainline when the feature is complete** <br/>
![FB Start](https://martinfowler.com/articles/branching-patterns/fb-start.png) <br/>
![FB Pull](https://martinfowler.com/articles/branching-patterns/fb-pull.png) <br/>
![FB Integrate](https://martinfowler.com/articles/branching-patterns/fb-integrate.png) <br/>

## Integration Frequency
**Definition**: how often we do integration has a remarkably powerful effect on how a team operates. <br/>
![Low Freq Start](https://martinfowler.com/articles/branching-patterns/low-freq-start.png) <br/>
![Low Freq M1](https://martinfowler.com/articles/branching-patterns/low-freq-M1.png) <br/>
![Low Freq VM](https://martinfowler.com/articles/branching-patterns/low-freq-VM.png) <br/>
