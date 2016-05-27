The AOP Framework  uses principles from Aspect Oriented Programming (https://en.wikipedia.org/wiki/Aspect-oriented_programming) to intercept and alter service behaviour on a running platform and without change to any deployed code.

The AOP framework has a number of key terms which are used to describe behaviour:
* *Point Cut* - The point at which the supplied code cuts into the existing flow and inserts its behaviour.   Within a point cut is an Intercept Point and Flow Position
* *Flow Position* - The point in the flow based on the service name, its package and the value of the pipeline
* *Intercept Point* - The point to invoke the Interceptor, whether its before or after a service or to invoke the Interceptor in place of the service.
* *Interceptor* - The actual code to execute.  This can be a mock framework, logger, timing tool, etc.
* *Advice* - The combination of a Point Cut and an Interceptor

## Intercept Points within a service flow

Here we have a sample of a three service call:

![Service Call Sequence](images/svc-calls.png)