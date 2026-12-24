# mmgateway.TranscriptionApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_transcription**](TranscriptionApi.md#create_transcription) | **POST** /v1/transcriptions | Create a transcription task
[**estimate_transcription**](TranscriptionApi.md#estimate_transcription) | **POST** /v1/transcriptions/estimate | Estimate a transcription request
[**get_transcription**](TranscriptionApi.md#get_transcription) | **GET** /v1/transcriptions/{transcription_id} | Retrieve a transcription task


# **create_transcription**
> TranscriptionTaskResponse create_transcription(transcription_request, idempotency_key=idempotency_key)

Create a transcription task

### Example

* Bearer (API key) Authentication (BearerAuth):

```python
import mmgateway
from mmgateway.models.transcription_request import TranscriptionRequest
from mmgateway.models.transcription_task_response import TranscriptionTaskResponse
from mmgateway.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = mmgateway.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (API key): BearerAuth
configuration = mmgateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mmgateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mmgateway.TranscriptionApi(api_client)
    transcription_request = mmgateway.TranscriptionRequest() # TranscriptionRequest | 
    idempotency_key = 'idempotency_key_example' # str | Client-generated key used to safely retry this create request. Reuse with a different body returns 409. (optional)

    try:
        # Create a transcription task
        api_response = api_instance.create_transcription(transcription_request, idempotency_key=idempotency_key)
        print("The response of TranscriptionApi->create_transcription:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TranscriptionApi->create_transcription: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **transcription_request** | [**TranscriptionRequest**](TranscriptionRequest.md)|  | 
 **idempotency_key** | **str**| Client-generated key used to safely retry this create request. Reuse with a different body returns 409. | [optional] 

### Return type

[**TranscriptionTaskResponse**](TranscriptionTaskResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Transcription accepted. |  * ETag - Version identifier for conditional polling. <br>  * Idempotency-Replayed - true when the response replays an earlier create request. <br>  * Link - Canonical task URL with rel&#x3D;\&quot;self\&quot;. <br>  * Location - Canonical URL of the created task resource. <br>  * Retry-After - Suggested number of seconds before polling again. <br>  |
**400** | Invalid request (invalid_request_error / unsupported_feature). |  -  |
**401** | Missing, unknown or expired API key (unauthorized). |  -  |
**402** | The estimated cost exceeds the remaining key or scope budget. |  -  |
**403** | Key not allowed to perform the request (forbidden). |  -  |
**404** | Model or task not found. |  -  |
**409** | Idempotency key conflicts with an earlier request. |  -  |
**422** | Validation Error |  -  |
**429** | Total request limit or rolling per-minute limit reached. |  * Retry-After - Suggested number of seconds before polling again. <br>  |
**502** | Generation service returned an error. |  -  |
**503** | No usable generation service is configured. |  -  |
**504** | Generation service timed out. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **estimate_transcription**
> EstimateResponse estimate_transcription(transcription_request)

Estimate a transcription request

### Example

* Bearer (API key) Authentication (BearerAuth):

```python
import mmgateway
from mmgateway.models.estimate_response import EstimateResponse
from mmgateway.models.transcription_request import TranscriptionRequest
from mmgateway.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = mmgateway.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (API key): BearerAuth
configuration = mmgateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mmgateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mmgateway.TranscriptionApi(api_client)
    transcription_request = mmgateway.TranscriptionRequest() # TranscriptionRequest | 

    try:
        # Estimate a transcription request
        api_response = api_instance.estimate_transcription(transcription_request)
        print("The response of TranscriptionApi->estimate_transcription:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TranscriptionApi->estimate_transcription: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **transcription_request** | [**TranscriptionRequest**](TranscriptionRequest.md)|  | 

### Return type

[**EstimateResponse**](EstimateResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | How auto mode would route the request, and its estimated cost. |  -  |
**400** | Invalid request (invalid_request_error / unsupported_feature). |  -  |
**401** | Missing, unknown or expired API key (unauthorized). |  -  |
**403** | Key not allowed to perform the request (forbidden). |  -  |
**404** | Model or task not found. |  -  |
**422** | Validation Error |  -  |
**502** | Generation service returned an error. |  -  |
**503** | No usable generation service is configured. |  -  |
**504** | Generation service timed out. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_transcription**
> TranscriptionTaskResponse get_transcription(transcription_id, if_none_match=if_none_match)

Retrieve a transcription task

### Example

* Bearer (API key) Authentication (BearerAuth):

```python
import mmgateway
from mmgateway.models.transcription_task_response import TranscriptionTaskResponse
from mmgateway.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = mmgateway.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (API key): BearerAuth
configuration = mmgateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mmgateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mmgateway.TranscriptionApi(api_client)
    transcription_id = 'transcription_id_example' # str | Opaque transcription id.
    if_none_match = 'if_none_match_example' # str | Previously returned ETag; unchanged resources return 304. (optional)

    try:
        # Retrieve a transcription task
        api_response = api_instance.get_transcription(transcription_id, if_none_match=if_none_match)
        print("The response of TranscriptionApi->get_transcription:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TranscriptionApi->get_transcription: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **transcription_id** | **str**| Opaque transcription id. | 
 **if_none_match** | **str**| Previously returned ETag; unchanged resources return 304. | [optional] 

### Return type

[**TranscriptionTaskResponse**](TranscriptionTaskResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Current transcription state. |  * ETag - Version identifier for conditional polling. <br>  * Link - Canonical task URL with rel&#x3D;\&quot;self\&quot;. <br>  * Retry-After - Suggested number of seconds before polling again. <br>  |
**304** | Unchanged transcription. |  -  |
**400** | Invalid request (invalid_request_error / unsupported_feature). |  -  |
**401** | Missing, unknown or expired API key (unauthorized). |  -  |
**403** | Key not allowed to perform the request (forbidden). |  -  |
**404** | Model or task not found. |  -  |
**422** | Validation Error |  -  |
**502** | Generation service returned an error. |  -  |
**503** | No usable generation service is configured. |  -  |
**504** | Generation service timed out. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

