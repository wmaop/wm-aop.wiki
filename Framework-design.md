The AOP Framework  uses principles from Aspect Oriented Programming (https://en.wikipedia.org/wiki/Aspect-oriented_programming) to intercept and alter service behaviour on a running platform and without change to any deployed code.

The AOP framework has a number of key terms which are used to describe behaviour:
* **Point Cut** - The point at which the supplied code cuts into the existing flow and inserts its behaviour.   Within a point cut is an Intercept Point and Flow Position
* **Flow Position** - The point in the flow based on the service name, its package and the value of the pipeline
* **Intercept Point** - The point to invoke the Interceptor, whether its _before_ or _after_ a service or to _invoke_ the Interceptor in place of the service.
* **Interceptor** - The actual code to execute.  This can be a mock service, logger, pipeline capture, timing tool, etc.
* **Advice** - The combination of a Point Cut and an Interceptor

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
* *CannedResponseInterceptor* - This returns the same IData every time its invoked.  Its useful to have where you want a mock with fixed behaviour or to insert data before a service is called
* *ExceptionInterceptor* - This raises an exception in the same way as if a service had thrown an exception or raised a fault.   This will interrupt the flow so taking the example above of the invoke, inserting the ExceptionInterceptor as Service D would cause the flow to be interrupted and Service C wouldn't be called.
* *PipelineCaptureInterceptor* - This interceptor captures the pipeline, incrementing its file version number every time its called.  Its like using the WmPublic equivalent service but with the benefit of not overwriting the file and no change to the code.   Would normally be used at a before  or after Intercept Point.
* *AssertionInterceptor* - This interceptor counts the number of times it is called. Would normally be used at a before  or after Intercept Point.
* *BddInterceptor* - This offers sophisticated BDD like functionality based on the other interceptors.   Details of its syntax is on Creating mocks from a RESTful call

All of these interceptors implement org.wmaop.chainprocessor.InterceptorChainProcessor

Fundemental to all of the behaviour is the AOPChainProcessor.   Its this class which you configure in the invokemanager.cnf file.   Its responsible for providing all the the Advice processing and calling of the interceptors when the condition for the PointCut is matched.   To change the behaviour of what happens register and unregisterInterceptors with it and make sure that it is enabled or disabled to switch the functionality on or off.   When disabled it has minimal overhead.

Interaction with the AOPChainProcessor is either by its getInstance() static method or by using the services in the pkg-wm-aop package

## Cost of Intercepting

When the AOPChainProcessor is disabled there is negligible overhead.   Cost of execution comes from:
* Applying wild cards to ServicePipelinePointcut - If matching a service based on a JEXL expression this will be more expensive than a string equals when matching against a fixed service name.   This will have the most impact on every service call
* Using JEXL pipeline expressions for Pointcut matches -  When applying an additional pipeline condition to the Pointcut this is an additional overhead but is only executed after the service name match succeeds so is therefore minimal overhead when testing service names and small when the service name matches.
* Executing an Interceptor - What's performed in an interceptor will govern the cost of calling it.  Generally this is usually on par with what its replacing or the cost of calling is acceptable because of the frequency of which its called.
Generally, if targeting specific services, then the cost of the framework is negligible.  Its only when trying to apply functionality across all services does any form of cost calculation come in to play.  Within a test environment, any costs involved wont be noticed.