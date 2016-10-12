
<a name="paths"></a>
## Paths

<a name="define-advice-adviceid-get"></a>
### Get advice details
```
GET /define/advice/{adviceId}
```


#### Description
Specify the adviceId to see details of that advice or leave the adviceId null for all registered advices.   Returned values is IData record structure of the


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



