## Goals
* Focus our work on tasks that have the biggest benefits for the lab.
* Improve the quality of our code.
* Learn from each other.
* Make pull request merging more straight forward.
* Make our progress transparent, 
  so that anybody can see what we are currently developing and what will we do next

## Allocating Work
1. Create issues with possible things to work one, either bugs or possible improvements.
2. Comment on the possible ways of solving them, and once we agree we set them as ready to create a pull request out of it.
3. Use that project section to sort all the issues by importance.
4. When you need something to do, pop the most important issue by moving it into your [kanban](https://github.com/seung-lab/neuroglancer/projects/1) queue.

We have already agreed on the goal of each task, and the general approach on how to implement it.
This should make merging easier.

## Commit Messages
Following JMS, we generally try to follow the commit conventions of the AngularJS team: https://gist.github.com/stephenparish/9941e89d80e2bc58a153 

## Unit Testing

Our current philosophy is that tests are valuable when essential code is tested. For instance, UI code is often easy to evaluate for correctness (with the caveat that changes to global CSS can break things you didn't notice). However, algorithmic code absolutely needs tests. Algorithms are easy to screw up, are often easy to test, and sometimes it's hard to tell that you did screw up until you run a giant job. The same goes for "engine" code.

While it is sometimes popular to argue that everything must be tested, this policy has pernicious effects. It will induce you to over-invest on things that don't matter and lock yourself into the status quo because changing the tests are a pain. Code velocity is the life of a project. Tests should be written where they aid in preventing costly mistakes and make it easier to change code where it matters. For algorithms, changing a single symbol can be a high-wire act, so tests add velocity by making maintainers feel more comfortable and by reducing the cost of retesting the code. On other code, where a mistake might not even be that bad, changing the tests to accommodate the change can be more costly than is justifiable.

### Policy

Effective April 13, 2017, pull requests should contain a "Declaration of Testing Sufficiency" that concisely describes why the submitted code contains sufficient unit tests, the nature of any manual testing, or why automated testing is not necessary.

Where technically feasible, unit testing should be integrated into TravisCI to ensure tests are run. 

## Frequent Answers
* When is code reviewing necessary?
* How many reviewers are necessary and how to choose them?
* How many commits should be in a Pull Requests?
* Small or Large Pull Requests?


