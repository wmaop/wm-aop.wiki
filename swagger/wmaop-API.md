# wm-aop


<a name="overview"></a>
## Overview
wm-aop RESTful API provides the ability to define mocks within webMethods Integration Server.  Note that where _paths_ are shown, they should be prepended with the base path, eg, when looking at /define/advice the actual path you call is /rest/org/wmaop/define/advice

Note that the examples show responses when the _Accept:_ header is set with _text/xml_.   Setting with _application/json_ is similarly valid where suitable for your tooling.  Without the _Accept:_ header you may receive a default response of html.

This documentation is auto-generated from the [Swagger definition of the API](https://github.com/wmaop/wm-aop/blob/master/src/docs/swagger/swagger_wmaop.yaml)


### Version information
*Version* : 1.1.1


### URI scheme
*Host* : localhost:5555  
*BasePath* : /rest/org/wmaop  
*Schemes* : HTTP




<a name="paths"></a>
## Paths

<a name="define-advice-adviceid-get"></a>
### Get advice details
```
GET /define/advice/{adviceId}
```


#### Description
Specify the adviceId to see details of that advice or leave the adviceId null for all registered advices.   Returned values is an IData record structure. 
#### Example
If we register a simple mock, such as that shown in define fixedResponse, then with
````
GET http://localhost:5555/rest/org/wmaop/define/advice/myMockinId
````
we receive the response of:
````
<?xml version="1.0" encoding="UTF-8"?>
<Values version="2.0">
    <value name="id">myMockingId</value>
    <value name="$resourceID">myMockingId</value>
    <record name="advice" javaclass="com.wm.util.Values">
        <record name="myMockingId" javaclass="com.wm.util.Values">
            <value name="adviceId">myMockingId</value>
            <value name="remit">SessionScope[5cf64a1073db108abcec86e8b9b84830]</value>
            <record name="pointcut" javaclass="com.wm.util.Values">
                <record name="flowPositionMatcher" javaclass="com.wm.util.Values">
                    <value name="id">pub.jms:send</value>
                    <value name="type">FlowPositionMatcher</value>
                    <value name="serviceName">pub.jms:send</value>
                </record>
                <value name="interceptPoint">INVOKE</value>
                <record name="pipelineMatcher" javaclass="com.wm.util.Values">
                    <value name="id">pub.jms:send</value>
                    <value name="type">AlwaysTrueMatcher</value>
                </record>
            </record>
            <record name="interceptor" javaclass="com.wm.util.Values">
                <record name="response0" javaclass="com.wm.util.Values">
                    <value name="fileName">mypipeline.xml</value>
                    <record name="JMSMessage" javaclass="com.wm.util.Values">
                        <record name="header" javaclass="com.wm.util.Values">
                            <value name="JMSCorrelationID">ABC123</value>
                        </record>
                    </record>
                </record>
                <number name="invokeCount" type="Integer">0</number>
                <value name="name">CannedResponse:</value>
                <value name="type">CannedResponseInterceptor</value>
                <value name="responseSequence">SEQUENTIAL</value>
            </record>
            <value name="state">ENABLED</value>
        </record>
    </record>
</Values>
````


#### Parameters

|Type|Name|Description|Schema|Default|
|---|---|---|---|---|
|**Path**|**adviceId**  <br>*optional*|Id of the advice.  Applies to any form of advice: scenario; exception; fixedResponse; assertion.|string||


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|IData structure of advices.|No Content|


#### Tags

* Default


<a name="define-advice-adviceid-delete"></a>
### Delete an advice
```
DELETE /define/advice/{adviceId}
```


#### Description
Delete an advice, reverting back to standard behaviour for that service."
#### Example
Deleting an advice with the id of _myMockingId_
````
DELETE http://localhost:5555/rest/org/wmaop/define/advice/myMockingId
````


#### Parameters

|Type|Name|Description|Schema|Default|
|---|---|---|---|---|
|**Path**|**adviceId**  <br>*required*|Id of the advice.  Applies to any form of advice: scenario; exception; fixedResponse; assertion.  The adviceId is mandatory otherwise no delete occurs.|string||


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|200 Returned in all cases even when no advice exists for the id|No Content|


#### Tags

* Default


<a name="define-assertion-adviceid-post"></a>
### Create an assertion
```
POST /define/assertion/{adviceId}
```


#### Parameters

|Type|Name|Description|Schema|Default|
|---|---|---|---|---|
|**Path**|**adviceId**  <br>*required*|The ID of the assertion|string||
|**Query**|**condition**  <br>*optional*||string||
|**Query**|**interceptPoint**  <br>*optional*||string||
|**Query**|**scope**  <br>*optional*||string||
|**Query**|**serviceName**  <br>*optional*||string||


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Status 200|No Content|


#### Tags

* Default


<a name="define-assertion-adviceid-get"></a>
### Get simplified details of the assertion
```
GET /define/assertion/{adviceId}
```


#### Description
Retrieves simplified details of the assertion to allow easy check of the number of times the assertion was invoked when its condition matched (Ie, pipeline state matched the condition applied or pure invokation count where no condition occurs).
#### Example
Making a request for the assertion name of _
````
http://localhost:5555/rest/org/wmaop/define/assertion/myMockingId
````
Gives the response of:
````
<?xml version="1.0" encoding="UTF-8"?>
<Values version="2.0">
    <value name="adviceId">PostAddAssertion</value>
    <value name="$resourceID">PostAddAssertion</value>
    <number name="invokeCount" type="Integer">0</number>
</Values>
````
Note that all registered advices are _assertable_ and as such you can specify any {adviceId} to retrieve its invoke count, e.g. ````GET http://localhost:5555/rest/org/wmaop/define/assertion/myMockingId```` to see an invoke count of the simple mock defined elsewhere here.


#### Parameters

|Type|Name|Description|Schema|Default|
|---|---|---|---|---|
|**Path**|**adviceId**  <br>*required*|The ID of the assertion or any other advice|string||


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|A response indicating the invoke count|[Assertion  Response](#assertion-response)|


#### Tags

* Default


<a name="define-assertion-adviceid-delete"></a>
### Delete an assertion by its assertionId
```
DELETE /define/assertion/{adviceId}
```


#### Parameters

|Type|Name|Description|Schema|Default|
|---|---|---|---|---|
|**Path**|**adviceId**  <br>*required*|The ID of the assertion|string||


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Status 200|No Content|


#### Tags

* Default


<a name="define-exception-adviceid-post"></a>
### Create an exception
```
POST /define/exception/{adviceId}
```


#### Parameters

|Type|Name|Description|Schema|Default|
|---|---|---|---|---|
|**Path**|**adviceId**  <br>*required*|The ID of the exception|string||


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Status 200|No Content|


#### Tags

* Default


<a name="define-exception-adviceid-delete"></a>
### Delete an exception
```
DELETE /define/exception/{adviceId}
```


#### Parameters

|Type|Name|Description|Schema|Default|
|---|---|---|---|---|
|**Path**|**adviceId**  <br>*required*|The ID of the exception|string||


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Status 200|No Content|


#### Tags

* Default


<a name="define-fixedresponse-adviceid-post"></a>
### Create a fixed response mock
```
POST /define/fixedResponse/{adviceId}
```


#### Parameters

|Type|Name|Description|Schema|Default|
|---|---|---|---|---|
|**Path**|**adviceId**  <br>*required*|The ID of the fixed response mock|string||


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Status 200|No Content|


#### Tags

* Default


<a name="define-fixedresponse-adviceid-delete"></a>
### Delete a fixed response mock
```
DELETE /define/fixedResponse/{adviceId}
```


#### Parameters

|Type|Name|Description|Schema|Default|
|---|---|---|---|---|
|**Path**|**adviceId**  <br>*required*|The ID of the fixed response mock|string||


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Status 200|No Content|


#### Tags

* Default


<a name="define-scenario-adviceid-post"></a>
### Create a scenario
```
POST /define/scenario/{adviceId}
```


#### Parameters

|Type|Name|Description|Schema|Default|
|---|---|---|---|---|
|**Path**|**adviceId**  <br>*required*|ID of the scenario.  When creating, overrides the value in the supplied scenario|string||


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Status 200|No Content|


#### Tags

* Default


<a name="define-scenario-adviceid-delete"></a>
### Delete a scenario
```
DELETE /define/scenario/{adviceId}
```


#### Parameters

|Type|Name|Description|Schema|Default|
|---|---|---|---|---|
|**Path**|**adviceId**  <br>*required*|ID of the scenario.  When creating, overrides the value in the supplied scenario|string||


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Status 200|No Content|


#### Tags

* Default


<a name="reset-get"></a>
### Reset the mocking framework based on scope
```
GET /reset
```


#### Parameters

|Type|Name|Description|Schema|Default|
|---|---|---|---|---|
|**Query**|**scope**  <br>*optional*|Scope defines the limit to what is reset.  Specifying a scope of ALL resets all scopes and stubs|string||


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Status 200|No Content|


#### Tags

* Control


<a name="state-post"></a>
### Set the global state of the framework
```
POST /state
```


#### Parameters

|Type|Name|Description|Schema|Default|
|---|---|---|---|---|
|**Query**|**enabled**  <br>*required*|true/false|string||


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Status 200|No Content|


#### Tags

* Default


<a name="state-get"></a>
### GET /state

#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Status 200|No Content|


#### Tags

* Default


<a name="verify-get"></a>
### GET /verify

#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Status 200|[status](#status)|


#### Produces

* `application/json`


#### Tags

* Default




<a name="definitions"></a>
## Definitions

<a name="assertion-response"></a>
### Assertion  Response

|Name|Description|Schema|
|---|---|---|
|**adviceId**  <br>*optional*|ID of the assertion or other advice|string|
|**invokeCount**  <br>*optional*|Number of times this assertion or advice was invoked|integer(int32)|


<a name="status"></a>
### status

|Name|Description|Schema|
|---|---|---|
|**status**  <br>*required*|Should show 'Mocking framework operational' if everything is ok|string|



