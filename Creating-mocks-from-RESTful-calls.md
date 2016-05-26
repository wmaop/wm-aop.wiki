The AOP framework has a number of RESTful services that make it possible to create mocks and add other functionality from favourite test tool such as Ready!API, etc.    Some services are for individual registrations, for example a mock or a capture, however trying to define behaviour where multiple things may occur is difficult using those.  To make it easier, it's possible to define a BDD style scenario which is similar to that offered in wm-jbehave and this gives an equivalent level of flexibility while using an XML syntax.

# Enabling testing from your favourite test tool

Use the definitions below to describe the scenario functionality and the individual calls to register and unregister a scenario or reset the mocking.
 
Note that you must have performed the installation of the _wm-aop_ framework within Integration Server in order to use this functionality, not just deployed the OrgWmAOP IS package.

To register a scenario, call your server with a POST to:  ``/rest/org/wmaop/define/scenario``   e.g:   ``http://localhost:5555/rest/org/wmaop/define/scenario``  and the body containing the scenario.

# Resetting and unregistering mocks and scenarios
* To fully reset which removes all the scenarios/mocks and disables the framework from intercepting, make a GET request to /rest/org/wmaop/reset
* To unregister a single scenario, make a DELETE request with ``/rest/org/wmaop/define/scenario/\<\<scenario id\>\>``   e.g. _/rest/org/wmaop/define/scenario/mockjmssend_
* Disable mocking without unregistering by using a GET call to the path ``/rest/org/wmaop/enabled/false``
* Re-enable with ``/rest/org/wmaop/enabled/true``   and see the current state with ``/rest/org/wmaop/enabled``

When writing tests it is good practice to send a _/rest/org/wmaop/reset_  as the first and last step.

# Structure of the XML scenario
![XML structure for defining mocks](images/xsd.png)

# Defining the inputs
Mocks are created with a Behaviour Driven approach to their declaration.   Each scenario details the _given_ service which will be intercepted and _when_ the condition occurs _then_ the mock returns data to the pipeline.   Its also possible for default behaviour to happen when there is no condition or match occurs.

The XML structure is:
````
<scenario id="... scenario identifier...">
    <given>
        ...service..
    </given>
    <when id="...when identifier..." condition="... a condition ...">
        <then>
            ...perform some task...  return... etc...
        </then>
    </when>
</scenario>
````

The schema for the structure is [located in bddSchema.xsd](https://raw.githubusercontent.com/wmaop/wm-aop/master/src/main/xsd/bddSchema.xsd)

# Specifying the service
In detail, the options for the _given_ service are:
````
<service intercepted="...intercept point...">serviceName</service>
````
The _intercepted_ attribute can be one of three values:
* *before* - The interception occurs before the service.  The service named is not replaced and is called after any of the when/then values execute.  This allows for data to be inserted in the pipeline before a service is called (Eg to change the behaviour of the service) or some other action to occur, e.g. capture the pipeline
* *invoke* - This will replace the named service with the functionality in the when/then.   The service is not called.
* *after* - The functionality in the when/return is called after the service.  Any pipeline values the service has created are available.   This can be used to change the values returned by a service or capture its output.

The _serviceName_ should be the regular format, copy'n'pasted from Designer, e.g.  the service _wm.tn.delivery:getRegisteredService_ would be represented as a mock fired in place of the original with the declaration:

````
    <given>
        <service intercepted="invoke">wm.tn.delivery:getRegisteredService</service>
    </given>
````

# When conditions
One or more when elements can appear in the scenario to determine if the service is intercepted and what the resulting response should be.

A _when_ consists of two attributes describing an _id_ and optionally a _condition_.  The _id_ provides descriptive detail, shown in the log when the condition is met and thereby giving easy traceability of what's happened when the scenario was executed.  The _condition_ must be a valid JEXL expression.   See [Pipeline expressions using JEXL](https://github.com/wmaop/wm-jbehave/wiki/Pipeline-Expressions-Using-JEXL) for more details on how to describe and use expressions to check the pipeline and documents for values.

## Conditional service interception
For a _given_, a _when_ can be added along with the _service_ to apply a condition to the interception. The service interception only applies when the condition evaluates as true.  If the condition is false, the service isn't intercepted and the actual service (Or another interceptor if one has been added for this service) is executed instead.  

````
    <given>
        <service intercepted="invoke">org.wmaop.foo:bar</service>
        <when id="triggerWhenTwoFoos" condition="foo == 2"/>
    </given>
````
In the example above the intercept occurs when ``foo == 2`` and the subsequent _when/then_ statements are executed.  If _foo_ doesn't exist or is another value nothing further is executed.

## Conditional returns
After the _given_, a series of _when_ entries can be declared.  They are executed in order and each can have an optional _condition_ attribute.

If no condition is required, i.e. always do something such as returning a fixed value from a mock, then the _condition_ attribute is not required.

Not specifying the _condition_ is also useful as an 'else' clause where a number of _when_ elements describe various test conditions and if all do not succeed then some default behaviour is required.

````
    <given> ....etc... </given>
    <when id="input 1" condition="input == 1">
        <then>
            <return><![CDATA[...etc...]]></return>
        </then>
    </when>
    <when id="input 2" condition="input == 2">
        <then>
            <return><![CDATA[...etc...]]></return>
        </then>
    </when>
    <when id="default">
        <then>
            <return><![CDATA[...etc...]]></return>
        </then>
    </when>
````

## Executing what you think you are executing..
This example shows that when the interception occurs there are three _when_ statements with the first two based on conditions and the third acting as a default.

If no default is specified, nothing happens - Ie, the intercept occurs but no action is taken so nothing is output or set to the pipeline.  This is particularly important when using _intercepted="invoke"_ in the service because it can result in the real service not being executed (Ie, it's been intercepted) but there's no action taking its place.   Be wary of this when wanting conditional interception.

The guidelines are:

* I want to replace a service with a mock - Within the service use _intercepted="invoke"_ and choose your outcome with a _then/when_
* I want my mock to return something or use the real service depending on a condition - Add a _when_ to the given with a _condition_, use _intercepted="invoke"_ with the service and choose your outcome with a _then/when_
* I want my mock to always return a value with conditions - Use multiple _when_ after the _given_, each with a _condition_ apart from the last one which has an _id_ only.  The last entry without a _condition_ is the default behaviour.  Combine  from the above two points if you want conditionally execute the set of _when_ statements or have them always executed.
* I only have one action to perform always - Specify a single _when_ with no _condition_ and whatever's required with the _then_ (See below)


# Then making something happen
The _then_ section of the scenario specifies what should happen.   Only one element can exist per then but multiple then elements can exist within a when to allow different things to happen, e.g. capture the pipeline and return some new content.

## Inserting data in the pipeline
Using the return element, IData can be inserted into the pipeline (if before/after specified as the intercepted element) or be used to replace the content of the service (If intercepted as 'invoke').   Note that IData must be encapsulated with a CDATA declaration.   Any existing values with the same name in the pipeline will be overwritten.
````
<then>
    <return><![CDATA[<IDataXMLCoder version="1.0">
        <record javaclass="com.wm.data.ISMemDataImpl">
            <value name="first">alpha</value>
            <value name="second">beta</value>
        </record></IDataXMLCoder>]]>
    </return>
</then>
````

## Throwing an exception
In some cases it may be required for a mocked service to throw an exception.   Use the throw element and specify the java exception class:
````
<then>
    <throw>java.lang.Exception</throw>
</then>
````

## Capturing the pipeline
Contents of the pipeline can be saved to file using the pipelineCapture element and specifying a location for the files:
````
<then>
    <pipelineCapture>directorytarget/pipelinefile.xml</pipelineCapture>
</then>
````
Each time the capture is executed, a count is appended to the file name so that the example above would be _pipelinefile-1.xml_ then _pipelinefile-2.xml_, etc    The ensures that captures are not overwritten.   Note that when the scenario is unregistered, registered again or the AOP framework reset then the count will always commence from 1 and will overwrite the files.   Run your scenario, capture the output then move the files to another location to retain them.

## Returning random content or sequential content
Where the mock is required to simulate varied behaviour, the _then_ can have a _dispatch_ attribute added to vary the output:

````
        <then dispatch="random">
            <return><![CDATA[<IDataXMLCoder version="1.0">
                <record javaclass="com.wm.data.ISMemDataImpl">
                    <value name="result">alpha</value>
                </record>
                </IDataXMLCoder>]]>
            </return>
            <return><![CDATA[<IDataXMLCoder version="1.0">
                <record javaclass="com.wm.data.ISMemDataImpl">
                    <value name="result">beta</value>
                </record>
                </IDataXMLCoder>]]>
            </return>
            <return><![CDATA[<IDataXMLCoder version="1.0">
                <record javaclass="com.wm.data.ISMemDataImpl">
                    <value name="result">gamma</value>
                </record>
            </IDataXMLCoder>]]>
            </return>
        </then>
````
By changing the _dispatch_ to _sequential_ the _then_ content is returned in order, looping around once all have been supplied.

# An example conditional mock
This example shows the ability to have multiple when conditions and a default behaviour if none of the conditions apply.
An example, simple service which can be found in OrgWmAOPTest is  _rootSvc_ which sequentially calls svcA -> svcB -> svcC 

![Mock services found in the OrgWmAOPTest package](images/mockServices.png)

Output from sub-service is a letter per service and an indicator that svcC has detected svcB has run:

![Output when executing rootSvc](images/mockServiceOutput.png)

We can create a mock of svcB by POSTing the following to _/rest/org/wmaop/define/scenario_
````
<scenario id="Test Aspect">
    <given>
        <service intercepted="invoke">org.wmaop.test.services:svcB</service>
    </given>
    <when id="input 1" condition="input == 1">
        <then>
            <return><![CDATA[<IDataXMLCoder version="1.0">
                <record javaclass="com.wm.data.ISMemDataImpl">
                    <value name="apple">alpha</value>
                </record>
            </IDataXMLCoder>]]>
            </return>
        </then>
    </when>
    <when id="input 2" condition="input == 2">
        <then>
            <return><![CDATA[<IDataXMLCoder version="1.0">
            <record javaclass="com.wm.data.ISMemDataImpl">
                <value name="apple">beta</value>
            </record>
        </IDataXMLCoder>]]>
        </return>
        </then>
    </when>
    <when id="default">
        <then>
            <return><![CDATA[<IDataXMLCoder version="1.0">
            <record javaclass="com.wm.data.ISMemDataImpl">
                <value name="apple">gamma</value>
            </record>
        </IDataXMLCoder>]]>
        </return>
        </then>
    </when>
</scenario>
````

We can then call _org.wmaop.test.services:rootSvc_  and without any input values, the 'default' will fire and the output from the service will be:

![Default output when mock doesnt fire](images/mocklDefaultResult.png)

When the _input_ variable is set to 1 we get the first condition executing:

![Result when mock executes](images/mockFireResult.png)