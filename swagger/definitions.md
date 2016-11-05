
<a name="definitions"></a>
## Definitions

<a name="assertion-response"></a>
### Assertion Response

|Name|Description|Schema|
|---|---|---|
|**adviceId**  <br>*optional*|ID of the assertion or other advice|string|
|**invokeCount**  <br>*optional*|Number of times this assertion or advice was invoked|integer(int32)|


<a name="enabled"></a>
### enabled

|Name|Description|Schema|
|---|---|---|
|**status**  <br>*optional*|Returns 'true' is mocking framework is enabled and operational otherwise 'false' indicating it is switched off and not intercepting calls.|string|


<a name="idata"></a>
### idata

|Name|Description|Schema|
|---|---|---|
|**status**  <br>*optional*|IData used to modify the pipeline|string|


<a name="status"></a>
### status

|Name|Description|Schema|
|---|---|---|
|**status**  <br>*required*|Should show 'Mocking framework operational' if everything is ok|string|



