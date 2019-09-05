## Open Development
All work of RestfulQueries happens directly on GitHub. Both core team members and external contributors send pull requests which go through the same review process. We basically use the [GitHub Flow](https://guides.github.com/introduction/flow/).

## Bugs

We are using GitHub Issues for our public bugs. We keep a close eye on this and try to make it clear when we have an internal fix in progress. Before filing a new task, try to make sure your problem doesn’t already exist.

## Your First Pull Request

To help you get your feet wet and get you familiar with our contribution process, check the issues section for [good first issues](https://github.com/apavlidi/RestfulQueries/issues). These issues contain bugs that have a relatively limited scope. This is a great place to get started.

If you decide to fix an issue, please be sure to check the comment thread in case somebody is already working on a fix. If nobody is working on it at the moment, please leave a comment stating that you intend to work on it so other people don’t accidentally duplicate your effort.

## Sending a Pull Request
**Before submitting a pull request**, please make sure the following is done:
*  Run: `mvn test` in the repository root.<br/>
*  Run: `mvn install` in the repository root.<br/>
> You can run ` mvn verify -PTSuiteReport` to generate reports using [JaCoCo](https://www.jacoco.org/jacoco/)

The core team is monitoring for pull requests. We will review your pull request and either merge it, request changes to it, or close it with an explanation

## Contribution Prerequisites
* You have Java 8 installed and maven at 3.6+
* You are familiar with Git.

## Style Guide
For code style we use a predefined style, the [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html). Be sure to set it on your IDE when refactoring your code.
