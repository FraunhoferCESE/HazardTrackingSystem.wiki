# JIRA SDK installation guide
[[JIRA SDK installation guide|Installation]]

# Development rules
These guidelines must be adhered to by all developers.

## Design rules
1. MVC separation of concerns is strictly enforced.

## Implementation rules
1. Use the Fraunhofer [[Eclipse code style sheet|files/Fraunhofer.xml]]
1. Daily push commits to working branches
1. Every Java class must have an associated unit test with 90% coverage prior to check-in
1. No compiler errors OR warnings allowed during commit.
1. All methods and classes must have Javadoc.
1. All unit tests in the project must pass prior to commit.
1. Meaningful variable, method, and class names only.

## Branching model
* We follow the branching model here: http://nvie.com/posts/a-successful-git-branching-model/
![](http://nvie.com/img/2009/12/Screen-shot-2009-12-24-at-11.32.03.png)