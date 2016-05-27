The AOP Framework  uses principles from Aspect Oriented Programming (https://en.wikipedia.org/wiki/Aspect-oriented_programming) to intercept and alter service behaviour on a running platform and without change to any deployed code.

The AOP framework has a number of key terms which are used to describe behaviour:
* *Point Cut* - The point at which the supplied code cuts into the existing flow and inserts its behaviour.   Within a point cut is an Intercept Point and Flow Position
* *Flow Position* - The point in the flow based on the service name, its package and the value of the pipeline
* *Intercept Point* - The point to invoke the Interceptor, whether its before or after a service or to invoke the Interceptor in place of the service.
* *Interceptor* - The actual code to execute.  This can be a mock framework, logger, timing tool, etc.
* *Advice* - The combination of a Point Cut and an Interceptor

## Intercept Points within a service flow

Here we have a sample of a three service call:

![Service Call Sequence](images/svc-call.png)

A calls B calls C in a simple service invocation chain.   These three service calls might be all within a flow service or could be one flow service, calling another then calling another.

### Intercept Point - Before

Let say the we want to alter the way that Service B operates and perform some action or call to a service before service B is called:

![Service with an intercept before](images/svc-before.png)

By using the AOP frameworks before  Intercept Point a service or call to some other functionality can happen before a service is invoked so thereby interacting with the pipeline to change the behaviour of Service B.   Examples of such behaviour might be to set or change a particular pipeline variable that change the way in which Service B operates or to capture the pipeline before the service executes and changes it.

### Intercept Point - After

Another alternative is to call a service after a service has been called:

![Service with an intercept after](images/svc-after.png)
