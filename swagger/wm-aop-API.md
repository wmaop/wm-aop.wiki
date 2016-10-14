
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
````GET http://localhost:5555/rest/org/wmaop/define/advice```` we receive:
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
|**Path**|**adviceId**  <br>*required*|Id of the advice.  Applies to any form of advice: scenario; exception; fixedResponse; assertion.|string||


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Status 200|No Content|


#### Tags

* Default


#### Example HTTP request

##### Request path
```
json :
"/define/advice/string"
```


<a name="define-advice-adviceid-delete"></a>
### Delete an advice
```
DELETE /define/advice/{adviceId}
```


#### Description
adviceId is mandatory otherwise no delete occurs.


#### Parameters

|Type|Name|Description|Schema|Default|
|---|---|---|---|---|
|**Path**|**adviceId**  <br>*required*|Id of the advice.  Applies to any form of advice: scenario; exception; fixedResponse; assertion.|string||


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Status 200|No Content|


#### Tags

* Default


#### Example HTTP request

##### Request path
```
json :
"/define/advice/string"
```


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


#### Example HTTP request

##### Request path
```
json :
"/define/assertion/string"
```


##### Request query
```
json :
{
  "condition" : "string",
  "interceptPoint" : "string",
  "scope" : "string",
  "serviceName" : "string"
}
```


<a name="define-assertion-adviceid-get"></a>
### Get details of the assertion
```
GET /define/assertion/{adviceId}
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


#### Example HTTP request

##### Request path
```
json :
"/define/assertion/string"
```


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


#### Example HTTP request

##### Request path
```
json :
"/define/assertion/string"
```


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


#### Example HTTP request

##### Request path
```
json :
"/define/exception/string"
```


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


#### Example HTTP request

##### Request path
```
json :
"/define/exception/string"
```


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


#### Example HTTP request

##### Request path
```
json :
"/define/fixedResponse/string"
```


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


#### Example HTTP request

##### Request path
```
json :
"/define/fixedResponse/string"
```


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


#### Example HTTP request

##### Request path
```
json :
"/define/scenario/string"
```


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


#### Example HTTP request

##### Request path
```
json :
"/define/scenario/string"
```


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


#### Example HTTP request

##### Request path
```
json :
"/reset"
```


##### Request query
```
json :
{
  "scope" : "string"
}
```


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


#### Example HTTP request

##### Request path
```
json :
"/state"
```


##### Request query
```
json :
{
  "enabled" : "string"
}
```


<a name="state-get"></a>
### GET /state

#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Status 200|No Content|


#### Tags

* Default


#### Example HTTP request

##### Request path
```
json :
"/state"
```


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


#### Example HTTP request

##### Request path
```
json :
"/verify"
```


#### Example HTTP response

##### Response 200
```
json :
{
  "status" : "string"
}
```



