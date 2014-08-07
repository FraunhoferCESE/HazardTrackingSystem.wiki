### Environment
* [[JIRA SDK installation guide|Installation]]
* [[Java 7 SDK|http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html]]
* [[Eclipse IDE|http://www.eclipse.org/downloads/]]
* [[Mockito - mocking framework for Java|https://code.google.com/p/mockito/]]

### Deployment
1. In JIRA dashboard, Gear->Add-ons->Manage add-ons, select "hts" and Uninstall
1. Click "Upload add-on" and add "hts-x.x-SNAPSHOP.jar"

### Design rules
1. MVC separation of concerns is strictly enforced.

### Implementation rules
1. Use the Fraunhofer [[Eclipse code style sheet|files/Fraunhofer.xml]]
1. Daily push commits to working branches
1. Every Java class must have an associated unit test with 90% coverage prior to check-in
1. No compiler errors OR warnings allowed during commit.
1. All methods and classes must have Javadoc.
1. All unit tests in the project must pass prior to commit.
1. Meaningful variable, method, and class names only.

### Git branching model
* We follow the branching model here: http://nvie.com/posts/a-successful-git-branching-model/

![](http://nvie.com/img/2009/12/Screen-shot-2009-12-24-at-11.32.03.png)