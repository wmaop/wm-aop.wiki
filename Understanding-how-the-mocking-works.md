The AOP Framework  uses principles from Aspect Oriented Programming (https://en.wikipedia.org/wiki/Aspect-oriented_programming) to intercept and alter service behaviour on a running platform without change to any deployed code.

The AOP framework has a number of key terms which are used to describe behaviour:
* **Point Cut** - The point at which the supplied code cuts into the existing flow and inserts its behaviour.   Within a point cut is an Intercept Point and Flow Position
* **Flow Position** - The point in the flow based on the service name, its package and the value of the pipeline
* **Intercept Point** - The point to invoke the Interceptor, whether its _before_ or _after_ a service or to _invoke_ the Interceptor in place of the service.
* **Interceptor** - The actual code to execute.  This can be a mock service, logger, pipeline capture, timing tool, etc.
* **Advice** - The combination of a Point Cut and an Interceptor

![](images/classstructure.png)

## Intercept Points within a service flow

Here we have a sample of flow of three services:

![Service Call Sequence](images/svc-call.png)

Service A is followed by a call to service B then a call to service C in a simple service call process.  These three service calls might be all within a flow service (Say a new flow service into which A, B and C have been added sequentially) or could be one flow service, calling another then calling another (Ie a call stack).

### Intercept Point - Before

As a first example, we want to alter the way that Service B operates and perform some action or call to a service _before_ service B is called:

![Service with an intercept before](images/svc-before.png)

By using the AOP framework  **_before_** Intercept Point a service or call to some other functionality can happen before a service is invoked so thereby interacting with the pipeline to change the behaviour of Service B.   Examples of such behaviour might be to set or change a particular pipeline variable that change the way in which Service B operates or to capture the pipeline before the service executes and changes it.

### Intercept Point - After

Another alternative is to call a service **_after_** a service has been called:

![Service with an intercept after](images/svc-after.png)

In this case, like before, the flow of the service calls is interrupted by a call to Service D, this time after service B has been called.   Once complete it continues on to Service C maintaining the original flow.   An example for doing this might be pipeline capture or to overwrite or alter the values returned by Service B.  This is achieved using the **_after_** Intercept Point.

### Intercept Point - Invoke

The third way of interacting is to simply replace Service B with Service D so that the **_invoke_** of the service is replaced with something else:

![Service with an invoke intercept to replace the service](images/svc-invoke.png)

This is more usual to replace the behaviour of Service B by an alternative service, in this case service D might be a mock which returns some fixed value.  This is achieved using the **_invoke_** Intercept Point.

An important note about intercepting is what happens when multiple interceptors are registered for the same Intercept Point and Flow Position:

* For **_before_** and **_after_** Intercept Points, _all_ interceptors at that Flow Position will execute.  This allows multiple behaviour such as changing the pipeline and capturing at the same point.
* For **_invoke_** only the first Interceptor to match will execute.   This ensures single behaviour to replicate the service that's being replaced.

## Interceptors to supply behaviour

Interceptors are responsible for actually doing something when the Point Cut has been applied and its applicable.   Interceptors in the framework allow you to perform many different behaviours:

* Mock a service to consistently return a value into the pipeline.  This 'canned response' gives the easiest way to return data
* Raise an exception instead of a service to interrupt flow and simulate an error
* Capture the pipeline to a file at any point making it possible to save data and use it as the basis of tests
* Perform checks within the flow by adding _Assertions_ that can prove a service has been called
* Use all of the above within an XML structure to define Behavioural Driven style of test that provides a way to describe multiple conditions and outcomes.

## General principles
Follow these simple rules to ensure you apply the interceptors at the correct location:

* If you want to use an assertion to verify behaviour of a service, use an Intercept Point of _before_ or _after_ and do not use _invoke_.
* To mock a service and replace its functionality with something else, use an Intercept Point of _invoke_.
* To insert into the pipeline or modify the pipeline contents without affecting any services, use a mock with an Intercept Point of _before_ or _after_.

## Anatomy of points around a service

![Adding ints service](images/addints.png)

The service show, _pub.math:addInts_, gives an example of thinking about how to mock a service, thinking about the *before*, *invoke* and *after*

### before and invoke 

If we wanted to add something _before_ this service, say as an assertion to check a value, we could use the following variables in a condition or function:
* total
* aValue
* num1
* num2

The same set of pipeline values applies when using _invoke_ to replace the service.  At both the _before_ and _invoke_ intercept points, the pipeline has been set up so that its ready for the service to be invoked and any association between pipeline and input has been performed.

### after

The _after_ intercept point has all of the pipeline values as the _before_ and _invoke_ and includes the output from the service (Either that explicitly stated in the service's outputs or inserted into the pipeline by the service).   What it **does not include** are the output assignments for the service.  So, in the example above, if we take _total_ of 5 and an _aValue_ of 4 at the _after_ point the output _value_ is now 9 (The output from the service) however **_total_ is still 5**.  

This is important to note and its misunderstanding could lead to failed assertions, etc if the condition is matching whats expected to be in the pipeline and not what the service is returning.

## Anatomy of points around a Transformer

![Adding ints transformer](images/addintstransformer.png)

This example is showing a service used as a transformer and the affect of intercepting around or instead of it.  As you know, transformers are lightweight in terms of the pipeline content that they have access to.  In this case, only the inputs and outputs are available such:

* **before** and **invoke** would only see the _num1_ and _num2_ values that had been associated.  The _total_ and _aValue_ would be null
* **after** has access to the inputs (_num1_ and _num2_ in this case) and the output _value_.  The assignment to _total_ would not have occurred at that point so would still be null

In effect **intercepting around a transformer has access only to what that transformer exposes as inputs and outputs**.

## Scope
Setting up a mock on an IS server with just one user works fine, but what happens when there are multiple users or multiple processes that may be trying to interact with the service that's being mocked?  Scoping the applicability of the mock can prevent unexpected or unwanted behaviour occurring while potentially simplifying or eliminating the need for a pipeline expression.  The framework offers the choice between scopes of Global, User and Session with defaults in most situations.

### Global Scope
Global is where the mock would apply irrespective of who or what is interacting with it.  Limiting interaction with the mock comes from using pipeline expressions to test the Flow Position for applicability (Ie, does the pipeline have the right values for this mock to apply or should the real service be used).

### Session Scope
Just like regular browsing, when interacting with IS its possible to create and maintain a session such that only interactions only apply to that session.   An example would be a test tool that creates a mock and receives a session cookie that it presents when setting up other mocks, executing the service under test and verifying the results.   Only the user of that session cookie would see and interact with the mocks, all other users would interact with the real services.

### User Scope
When the use of sessions is not applicable, such as long running interactions, multiple callers to the mocks or the tooling not supporting sessions, then its possible to define the interaction based on the authenticated user that defines the mock.  For example, if a mock was created using _Developer_ as the authenticated user then anyone else authenticating with Developer would use that mock.  A user authenticated with _Administrator_ or another account would not see the mock.

## Flow Position Matching
The framework makes a decision on whether to use a mock by matching the Flow Position with that defined for the Interceptor.   The default flow position matching uses the fully qualified service name as one of the tests within the PointCut (The other being a match for the pipeline content).   Matching on the service name works in a lot of cases but what happens with the condition when mocking _serviceGamma_ you want interactions from _serviceAlpha_ to use the mock but calls from _serviceBeta_ to use the real service.

The Calling Service Position matching allows the name of the calling package, namespace or fully qualified service name to act as the condition by which the mock is matched for use.
