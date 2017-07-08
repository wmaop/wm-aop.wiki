# Welcome
WmAOP is an Aspect Oriented style framework for Software AG webMethods that allows the dynamic creation of mocks and interceptors which can be conditionally invoked when services are executing.   It is also the foundation for [wm-jbehave](https://github.com/wmaop/wm-jbehave/wiki) that offers Behaviour Driven Unit Testing from within Software AG Designer.  When you have these components installed you will be able to:

* Create mocks of IS services
* Apply conditions to mocks so that they only execute when the pipeline contents meet that condition
* Raise an exception based on a condition or in place of a service
* Capture the pipeline to file before or after a service is called
* Modify or insert content into the pipeline
* Have a series of conditions for a mocked service with a default if none of the conditions match
* Create assertions that can apply before or after a service so that its possible to prove a service has been executed.   Assertions can also have conditions to verify that the pipeline had the expected content.
* Return either random or sequenced content from a mock to very its output every time its called
* Use the [wm-jbehave](https://github.com/wmaop/wm-jbehave/wiki) functionality for Behaviour Driven Unit Testing within Designer and execute tests with the in-built JUnit 

## Getting started
* [Familiarize yourself with how the mocking works](Understanding-how-the-mocking-works)
* [Add the framework and configuration to Integration Server](Installation%20within%20Integration%20Server)
* Take a look at [creating mocks using RESTful services](Creating-mocks-from-RESTful-calls)
* Explore how to write unit tests in a [Behavioural Driven style using wm-jbehave](https://github.com/wmaop/wm-jbehave/wiki)
* Use the [OrgWmAOPSample](https://github.com/wmaop/OrgWmAOPSample/wiki) and [OrgWmAOPTest](https://github.com/wmaop/OrgWmAOPTest/wiki) packages for examples of testing with the framework

## Latest versions
* wm-aop [ ![Download](https://api.bintray.com/packages/wm-aop/maven/wm-aop/images/download.svg) ](https://bintray.com/wm-aop/maven/wm-aop/_latestVersion)
* wm-aop-util [ ![Download](https://api.bintray.com/packages/wm-aop/maven/wm-aop-util/images/download.svg) ](https://bintray.com/wm-aop/maven/wm-aop-util/_latestVersion)
* [commons-jexl3-3.0.jar](http://central.maven.org/maven2/org/apache/commons/commons-jexl3/3.0/commons-jexl3-3.0.jar)

* wm-jbehave [ ![Download](https://api.bintray.com/packages/wm-aop/maven/wm-jbehave/images/download.svg) ](https://bintray.com/wm-aop/maven/wm-jbehave/_latestVersion)

* OrgWmAOP [ ![Download](https://api.bintray.com/packages/wmaop/generic/OrgWmAOP/images/download.svg) ](https://bintray.com/wmaop/generic/OrgWmAOP/_latestVersion)
* OrgWmAOPSample [ ![Download](https://api.bintray.com/packages/wmaop/generic/OrgWmAOPSample/images/download.svg) ](https://bintray.com/wmaop/generic/OrgWmAOPSample/_latestVersion)
* OrgWmAOPTest [ ![Download](https://api.bintray.com/packages/wmaop/generic/OrgWmAOPTest/images/download.svg) ](https://bintray.com/wmaop/generic/OrgWmAOPTest/_latestVersion)

## Knowing More

If you have further questions, feel free to send them to info@wmaop.org
