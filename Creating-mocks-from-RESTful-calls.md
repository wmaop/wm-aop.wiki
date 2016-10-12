The AOP framework has a number of RESTful services that make it possible to create mocks and add other functionality from favourite test tool such as Ready!API, etc.    Some services are for individual registrations, for example a mock or a capture, however trying to define behaviour where multiple things may occur is difficult using those.  To make it easier, it's possible to define a BDD style scenario which is similar to that offered in wm-jbehave and this gives an equivalent level of flexibility while using an XML syntax.

## Enabling testing from your favourite test tool

Use the definitions below to describe the scenario functionality and the individual calls to register and unregister a scenario or reset the mocking.
 
Note that you must have performed the installation of the _wm-aop_ framework within Integration Server in order to use this functionality, not just deployed the OrgWmAOP IS package.

## Resetting and unregistering mocks
* To fully reset which removes all the scenarios/mocks and disables the framework from intercepting, make a GET request to ``/rest/org/wmaop/reset?scope=ALL``   Note the use of the _ALL_ scope which removes Global, Session and User scoped mocks, etc.  This should be used with caution on a shared server as it potentially disrupts other users that may be relying on their own mocks.
* Selective resetting, based on scope is by specifying the scope as a query parameter, E.g. ``/rest/org/wmaop/reset?scope=SESSION`` or when a user scope is specified for the current authenticated user ``/rest/org/wmaop/reset?scope=USER``
* Disable mocking without unregistering by using a GET call to the path ``/rest/org/wmaop/state?enabled=false``  Note this is a disabling of all mocks irrespective of scope.
* Re-enable with ``/rest/org/wmaop/state?enabled=true``   and see the current state with ``/rest/org/wmaop/state``

When writing tests it is good practice to send a _/rest/org/wmaop/reset_  as the first and last step, using the scopes applicable.

## Defining and querying with RESTful interaction
The framework allows the definition of mocks, assertions, etc using RESTful interactions and supplying parameters as part of the query and responses as the body.   

When supplying query parameters _ensure that correctly URL escaping is applied, e.g. spaces are encoded as %20 etc._

For each interaction below, the parameter name has a description and how it must be supplied, e.g as a _Query_ param on the URL or as the _Body_ of the request.

The parameters are generally defined as:
* _adviceId_ - Used to identify the advice (Ie, the mock, assertion, etc) either set up or retrieved.  This is usually  applied as the resource id on the path as the next part of the URL after the RESTful service, e.g defining a mock with an adviceId of _myAdviceID_ would be ``/rest/org/wmaop/define/fixedResponse/_myAdviceID_?serviceName=etc...``
* _serviceName_ - Fully qualified name of the service such as _org.wmaop.foo:bar_, as you'd see from copy and pasting the service from Designer into a text field.
* _condition_ - A JEXL pipeline expression to test whether this mock is applicable.  See [Pipeline Expressions Using JEXL](https://github.com/wmaop/wm-jbehave/wiki/Pipeline-Expressions-Using-JEXL) for details on how to define the expressions.
* _interceptPoint_ - The point of interception and one of either _before_, _invoke_ or _after_ (Case insensitive)
* scope - The scope to which this mock applies and can be either _session_, _user_ or _global_ (Case insensitive)
* _username_ - When the scope is _user_ the username to which this applies.  If not supplied then the user is assumed to be the authenticated user making the call.
* _calledBy_ - The service, package or namespace which called this service used to restrict interaction based on the call stack - Ie, any service in the call stack which matches this declaration.  Examples could be: _OrgWmAOP_ for the package; _org.wmaop.pub_ for a namespace; or the fully qualified service _org.wmaop.pub:foo_

Each applicable service call is described below along with a snippet from SoapUI to give an example interaction.

## Defining a fixed response mock
|Parameter|As|Description|
|:---|:---:|:---|
|adviceId|Path|The id assigned to this mock|
|serviceName|Query|Fully qualified name of the service|
|condition|Query|The pipeline condition|
|interceptPoint|Query|The point of interception|
|scope|Query|The scope|
|username|Query|The user to which this applies, only required when scope is USER|
| |Body|The IData XML used as the result of interacting with this mock|





