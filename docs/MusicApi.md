# mmgateway.MusicApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_music**](MusicApi.md#create_music) | **POST** /v1/music | Create a music task
[**estimate_music**](MusicApi.md#estimate_music) | **POST** /v1/music/estimate | Estimate a music request
[**get_music**](MusicApi.md#get_music) | **GET** /v1/music/{music_id} | Retrieve a music task


# **create_music**
> MusicTaskResponse create_music(music_request, idempotency_key=idempotency_key)

Create a music task

### Example

* Bearer (API key) Authentication (BearerAuth):

```python
import mmgateway
from mmgateway.models.music_request import MusicRequest
from mmgateway.models.music_task_response import MusicTaskResponse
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
    api_instance = mmgateway.MusicApi(api_client)
    music_request = mmgateway.MusicRequest() # MusicRequest | 
    idempotency_key = 'idempotency_key_example' # str | Client-generated key used to safely retry this create request. Reuse with a different body returns 409. (optional)

    try:
        # Create a music task
        api_response = api_instance.create_music(music_request, idempotency_key=idempotency_key)
        print("The response of MusicApi->create_music:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MusicApi->create_music: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **music_request** | [**MusicRequest**](MusicRequest.md)|  | 
 **idempotency_key** | **str**| Client-generated key used to safely retry this create request. Reuse with a different body returns 409. | [optional] 

### Return type

[**MusicTaskResponse**](MusicTaskResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | The music task was accepted. |  * ETag - Version identifier for conditional polling. <br>  * Idempotency-Replayed - true when the response replays an earlier create request. <br>  * Link - Canonical task URL with rel&#x3D;\&quot;self\&quot;. <br>  * Location - Canonical URL of the created task resource. <br>  * Retry-After - Suggested number of seconds before polling again. <br>  |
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

# **estimate_music**
> EstimateResponse estimate_music(music_request)

Estimate a music request

### Example

* Bearer (API key) Authentication (BearerAuth):

```python
import mmgateway
from mmgateway.models.estimate_response import EstimateResponse
from mmgateway.models.music_request import MusicRequest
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
    api_instance = mmgateway.MusicApi(api_client)
    music_request = mmgateway.MusicRequest() # MusicRequest | 

    try:
        # Estimate a music request
        api_response = api_instance.estimate_music(music_request)
        print("The response of MusicApi->estimate_music:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MusicApi->estimate_music: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **music_request** | [**MusicRequest**](MusicRequest.md)|  | 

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

# **get_music**
> MusicTaskResponse get_music(music_id, if_none_match=if_none_match)

Retrieve a music task

### Example

* Bearer (API key) Authentication (BearerAuth):

```python
import mmgateway
from mmgateway.models.music_task_response import MusicTaskResponse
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
    api_instance = mmgateway.MusicApi(api_client)
    music_id = 'music_id_example' # str | Opaque music task id.
    if_none_match = 'if_none_match_example' # str | Previously returned ETag; unchanged resources return 304. (optional)

    try:
        # Retrieve a music task
        api_response = api_instance.get_music(music_id, if_none_match=if_none_match)
        print("The response of MusicApi->get_music:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MusicApi->get_music: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **music_id** | **str**| Opaque music task id. | 
 **if_none_match** | **str**| Previously returned ETag; unchanged resources return 304. | [optional] 

### Return type

[**MusicTaskResponse**](MusicTaskResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The latest music task state. |  * ETag - Version identifier for conditional polling. <br>  * Link - Canonical task URL with rel&#x3D;\&quot;self\&quot;. <br>  * Retry-After - Suggested number of seconds before polling again. <br>  |
**304** | The task representation has not changed. |  -  |
**400** | Invalid request (invalid_request_error / unsupported_feature). |  -  |
**401** | Missing, unknown or expired API key (unauthorized). |  -  |
**403** | Key not allowed to perform the request (forbidden). |  -  |
**404** | Unknown music task id. |  -  |
**422** | Validation Error |  -  |
**502** | Generation service returned an error. |  -  |
**503** | No usable generation service is configured. |  -  |
**504** | Generation service timed out. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

