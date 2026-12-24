# mmgateway.ManagementApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**delete_management_backend**](ManagementApi.md#delete_management_backend) | **DELETE** /v1/management/backends/{name} | Delete Backend
[**delete_management_key**](ManagementApi.md#delete_management_key) | **DELETE** /v1/management/keys/{key_id} | Delete Key
[**delete_management_plugin**](ManagementApi.md#delete_management_plugin) | **DELETE** /v1/management/plugins/{plugin_id} | Delete Plugin
[**delete_management_proxy**](ManagementApi.md#delete_management_proxy) | **DELETE** /v1/management/proxies/{domain} | Delete Proxy
[**discover_management_backend_models**](ManagementApi.md#discover_management_backend_models) | **POST** /v1/management/backends/discover-models | Discover Backend Models
[**get_management_builtin_models**](ManagementApi.md#get_management_builtin_models) | **GET** /v1/management/backend-types/{provider_type}/models | Get Builtin Models
[**get_management_config**](ManagementApi.md#get_management_config) | **GET** /v1/management/config | Get Config
[**get_management_metrics**](ManagementApi.md#get_management_metrics) | **GET** /v1/management/metrics | Get Metrics
[**get_management_plugin_store**](ManagementApi.md#get_management_plugin_store) | **GET** /v1/management/plugins | Get Store
[**get_management_status**](ManagementApi.md#get_management_status) | **GET** /v1/management/status | Get Status
[**install_management_git_hub_plugin**](ManagementApi.md#install_management_git_hub_plugin) | **POST** /v1/management/plugins/install | Install Github
[**list_management_tasks**](ManagementApi.md#list_management_tasks) | **GET** /v1/management/tasks | List Tasks
[**list_management_usage**](ManagementApi.md#list_management_usage) | **GET** /v1/management/usage | List Usage
[**put_management_backend**](ManagementApi.md#put_management_backend) | **PUT** /v1/management/backends/{name} | Put Backend
[**put_management_key**](ManagementApi.md#put_management_key) | **PUT** /v1/management/keys/{key_id} | Put Key
[**put_management_plugin**](ManagementApi.md#put_management_plugin) | **PUT** /v1/management/plugins/{plugin_id} | Put Plugin
[**put_management_proxy**](ManagementApi.md#put_management_proxy) | **PUT** /v1/management/proxies/{domain} | Put Proxy
[**reload_management_plugin**](ManagementApi.md#reload_management_plugin) | **POST** /v1/management/plugins/{plugin_id}/reload | Reload Plugin
[**replace_management_config**](ManagementApi.md#replace_management_config) | **PUT** /v1/management/config | Replace Config
[**update_management_git_hub_plugin**](ManagementApi.md#update_management_git_hub_plugin) | **POST** /v1/management/plugins/{plugin_id}/update | Update Plugin


# **delete_management_backend**
> ManagementConfigResponse delete_management_backend(name, if_match=if_match)

Delete Backend

### Example

* Bearer (Management API key) Authentication (ManagementAuth):

```python
import mmgateway
from mmgateway.models.management_config_response import ManagementConfigResponse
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

# Configure Bearer authorization (Management API key): ManagementAuth
configuration = mmgateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mmgateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mmgateway.ManagementApi(api_client)
    name = 'name_example' # str | 
    if_match = 'if_match_example' # str | Current configuration revision (ETag). (optional)

    try:
        # Delete Backend
        api_response = api_instance.delete_management_backend(name, if_match=if_match)
        print("The response of ManagementApi->delete_management_backend:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagementApi->delete_management_backend: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**|  | 
 **if_match** | **str**| Current configuration revision (ETag). | [optional] 

### Return type

[**ManagementConfigResponse**](ManagementConfigResponse.md)

### Authorization

[ManagementAuth](../README.md#ManagementAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**401** | Missing, unknown or expired API key (unauthorized). |  -  |
**404** | Model or task not found. |  -  |
**412** | Configuration changed; reload before saving. |  -  |
**422** | Validation Error |  -  |
**428** | A current If-Match revision is required. |  -  |
**503** | No usable generation service is configured. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_management_key**
> ManagementConfigResponse delete_management_key(key_id, if_match=if_match)

Delete Key

### Example

* Bearer (Management API key) Authentication (ManagementAuth):

```python
import mmgateway
from mmgateway.models.management_config_response import ManagementConfigResponse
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

# Configure Bearer authorization (Management API key): ManagementAuth
configuration = mmgateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mmgateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mmgateway.ManagementApi(api_client)
    key_id = 'key_id_example' # str | 
    if_match = 'if_match_example' # str | Current configuration revision (ETag). (optional)

    try:
        # Delete Key
        api_response = api_instance.delete_management_key(key_id, if_match=if_match)
        print("The response of ManagementApi->delete_management_key:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagementApi->delete_management_key: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **key_id** | **str**|  | 
 **if_match** | **str**| Current configuration revision (ETag). | [optional] 

### Return type

[**ManagementConfigResponse**](ManagementConfigResponse.md)

### Authorization

[ManagementAuth](../README.md#ManagementAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**401** | Missing, unknown or expired API key (unauthorized). |  -  |
**404** | Model or task not found. |  -  |
**412** | Configuration changed; reload before saving. |  -  |
**422** | Validation Error |  -  |
**428** | A current If-Match revision is required. |  -  |
**503** | No usable generation service is configured. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_management_plugin**
> PluginStore delete_management_plugin(plugin_id, if_match=if_match)

Delete Plugin

Uninstall, releasing old generations after their in-flight requests complete.

### Example

* Bearer (Management API key) Authentication (ManagementAuth):

```python
import mmgateway
from mmgateway.models.plugin_store import PluginStore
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

# Configure Bearer authorization (Management API key): ManagementAuth
configuration = mmgateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mmgateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mmgateway.ManagementApi(api_client)
    plugin_id = 'plugin_id_example' # str | 
    if_match = 'if_match_example' # str | Current configuration revision (ETag). (optional)

    try:
        # Delete Plugin
        api_response = api_instance.delete_management_plugin(plugin_id, if_match=if_match)
        print("The response of ManagementApi->delete_management_plugin:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagementApi->delete_management_plugin: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **plugin_id** | **str**|  | 
 **if_match** | **str**| Current configuration revision (ETag). | [optional] 

### Return type

[**PluginStore**](PluginStore.md)

### Authorization

[ManagementAuth](../README.md#ManagementAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**401** | Missing, unknown or expired API key (unauthorized). |  -  |
**404** | Model or task not found. |  -  |
**412** | Configuration changed; reload before saving. |  -  |
**422** | Validation Error |  -  |
**428** | A current If-Match revision is required. |  -  |
**503** | No usable generation service is configured. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_management_proxy**
> ManagementConfigResponse delete_management_proxy(domain, if_match=if_match)

Delete Proxy

### Example

* Bearer (Management API key) Authentication (ManagementAuth):

```python
import mmgateway
from mmgateway.models.management_config_response import ManagementConfigResponse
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

# Configure Bearer authorization (Management API key): ManagementAuth
configuration = mmgateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mmgateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mmgateway.ManagementApi(api_client)
    domain = 'domain_example' # str | 
    if_match = 'if_match_example' # str | Current configuration revision (ETag). (optional)

    try:
        # Delete Proxy
        api_response = api_instance.delete_management_proxy(domain, if_match=if_match)
        print("The response of ManagementApi->delete_management_proxy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagementApi->delete_management_proxy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain** | **str**|  | 
 **if_match** | **str**| Current configuration revision (ETag). | [optional] 

### Return type

[**ManagementConfigResponse**](ManagementConfigResponse.md)

### Authorization

[ManagementAuth](../README.md#ManagementAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**401** | Missing, unknown or expired API key (unauthorized). |  -  |
**404** | Model or task not found. |  -  |
**412** | Configuration changed; reload before saving. |  -  |
**422** | Validation Error |  -  |
**428** | A current If-Match revision is required. |  -  |
**503** | No usable generation service is configured. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **discover_management_backend_models**
> BackendModelDiscovery discover_management_backend_models(managed_backend)

Discover Backend Models

Read the draft backend's upstream models API without saving any configuration.

### Example

* Bearer (Management API key) Authentication (ManagementAuth):

```python
import mmgateway
from mmgateway.models.backend_model_discovery import BackendModelDiscovery
from mmgateway.models.managed_backend import ManagedBackend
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

# Configure Bearer authorization (Management API key): ManagementAuth
configuration = mmgateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mmgateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mmgateway.ManagementApi(api_client)
    managed_backend = mmgateway.ManagedBackend() # ManagedBackend | 

    try:
        # Discover Backend Models
        api_response = api_instance.discover_management_backend_models(managed_backend)
        print("The response of ManagementApi->discover_management_backend_models:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagementApi->discover_management_backend_models: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **managed_backend** | [**ManagedBackend**](ManagedBackend.md)|  | 

### Return type

[**BackendModelDiscovery**](BackendModelDiscovery.md)

### Authorization

[ManagementAuth](../README.md#ManagementAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**401** | Missing, unknown or expired API key (unauthorized). |  -  |
**404** | Model or task not found. |  -  |
**422** | Validation Error |  -  |
**503** | No usable generation service is configured. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_management_builtin_models**
> BackendModelCatalog get_management_builtin_models(provider_type)

Get Builtin Models

### Example

* Bearer (Management API key) Authentication (ManagementAuth):

```python
import mmgateway
from mmgateway.models.backend_model_catalog import BackendModelCatalog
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

# Configure Bearer authorization (Management API key): ManagementAuth
configuration = mmgateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mmgateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mmgateway.ManagementApi(api_client)
    provider_type = 'provider_type_example' # str | 

    try:
        # Get Builtin Models
        api_response = api_instance.get_management_builtin_models(provider_type)
        print("The response of ManagementApi->get_management_builtin_models:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagementApi->get_management_builtin_models: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **provider_type** | **str**|  | 

### Return type

[**BackendModelCatalog**](BackendModelCatalog.md)

### Authorization

[ManagementAuth](../README.md#ManagementAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**401** | Missing, unknown or expired API key (unauthorized). |  -  |
**404** | Model or task not found. |  -  |
**422** | Validation Error |  -  |
**503** | No usable generation service is configured. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_management_config**
> ManagementConfigResponse get_management_config()

Get Config

### Example

* Bearer (Management API key) Authentication (ManagementAuth):

```python
import mmgateway
from mmgateway.models.management_config_response import ManagementConfigResponse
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

# Configure Bearer authorization (Management API key): ManagementAuth
configuration = mmgateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mmgateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mmgateway.ManagementApi(api_client)

    try:
        # Get Config
        api_response = api_instance.get_management_config()
        print("The response of ManagementApi->get_management_config:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagementApi->get_management_config: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**ManagementConfigResponse**](ManagementConfigResponse.md)

### Authorization

[ManagementAuth](../README.md#ManagementAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**401** | Missing, unknown or expired API key (unauthorized). |  -  |
**404** | Model or task not found. |  -  |
**422** | Request validation failed or a task failed. |  -  |
**503** | No usable generation service is configured. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_management_metrics**
> ManagementMetrics get_management_metrics()

Get Metrics

### Example

* Bearer (Management API key) Authentication (ManagementAuth):

```python
import mmgateway
from mmgateway.models.management_metrics import ManagementMetrics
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

# Configure Bearer authorization (Management API key): ManagementAuth
configuration = mmgateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mmgateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mmgateway.ManagementApi(api_client)

    try:
        # Get Metrics
        api_response = api_instance.get_management_metrics()
        print("The response of ManagementApi->get_management_metrics:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagementApi->get_management_metrics: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**ManagementMetrics**](ManagementMetrics.md)

### Authorization

[ManagementAuth](../README.md#ManagementAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**401** | Missing, unknown or expired API key (unauthorized). |  -  |
**404** | Model or task not found. |  -  |
**422** | Request validation failed or a task failed. |  -  |
**503** | No usable generation service is configured. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_management_plugin_store**
> PluginStore get_management_plugin_store()

Get Store

Discover bundled, local and installed GitHub plugins without executing them.

### Example

* Bearer (Management API key) Authentication (ManagementAuth):

```python
import mmgateway
from mmgateway.models.plugin_store import PluginStore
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

# Configure Bearer authorization (Management API key): ManagementAuth
configuration = mmgateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mmgateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mmgateway.ManagementApi(api_client)

    try:
        # Get Store
        api_response = api_instance.get_management_plugin_store()
        print("The response of ManagementApi->get_management_plugin_store:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagementApi->get_management_plugin_store: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**PluginStore**](PluginStore.md)

### Authorization

[ManagementAuth](../README.md#ManagementAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**401** | Missing, unknown or expired API key (unauthorized). |  -  |
**404** | Model or task not found. |  -  |
**422** | Request validation failed or a task failed. |  -  |
**503** | No usable generation service is configured. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_management_status**
> ManagementStatus get_management_status()

Get Status

### Example

* Bearer (Management API key) Authentication (ManagementAuth):

```python
import mmgateway
from mmgateway.models.management_status import ManagementStatus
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

# Configure Bearer authorization (Management API key): ManagementAuth
configuration = mmgateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mmgateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mmgateway.ManagementApi(api_client)

    try:
        # Get Status
        api_response = api_instance.get_management_status()
        print("The response of ManagementApi->get_management_status:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagementApi->get_management_status: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**ManagementStatus**](ManagementStatus.md)

### Authorization

[ManagementAuth](../README.md#ManagementAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**401** | Missing, unknown or expired API key (unauthorized). |  -  |
**404** | Model or task not found. |  -  |
**422** | Request validation failed or a task failed. |  -  |
**503** | No usable generation service is configured. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **install_management_git_hub_plugin**
> PluginStore install_management_git_hub_plugin(git_hub_plugin_install, if_match=if_match)

Install Github

Fetch a public GitHub package, validate it, persist and atomically activate it.

### Example

* Bearer (Management API key) Authentication (ManagementAuth):

```python
import mmgateway
from mmgateway.models.git_hub_plugin_install import GitHubPluginInstall
from mmgateway.models.plugin_store import PluginStore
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

# Configure Bearer authorization (Management API key): ManagementAuth
configuration = mmgateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mmgateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mmgateway.ManagementApi(api_client)
    git_hub_plugin_install = mmgateway.GitHubPluginInstall() # GitHubPluginInstall | 
    if_match = 'if_match_example' # str | Current configuration revision (ETag). (optional)

    try:
        # Install Github
        api_response = api_instance.install_management_git_hub_plugin(git_hub_plugin_install, if_match=if_match)
        print("The response of ManagementApi->install_management_git_hub_plugin:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagementApi->install_management_git_hub_plugin: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **git_hub_plugin_install** | [**GitHubPluginInstall**](GitHubPluginInstall.md)|  | 
 **if_match** | **str**| Current configuration revision (ETag). | [optional] 

### Return type

[**PluginStore**](PluginStore.md)

### Authorization

[ManagementAuth](../README.md#ManagementAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**401** | Missing, unknown or expired API key (unauthorized). |  -  |
**404** | Model or task not found. |  -  |
**412** | Configuration changed; reload before saving. |  -  |
**422** | Validation Error |  -  |
**428** | A current If-Match revision is required. |  -  |
**503** | No usable generation service is configured. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_management_tasks**
> ManagementTaskList list_management_tasks(modality=modality, status=status, key_id=key_id, backend=backend, offset=offset, limit=limit)

List Tasks

### Example

* Bearer (Management API key) Authentication (ManagementAuth):

```python
import mmgateway
from mmgateway.models.management_task_list import ManagementTaskList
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

# Configure Bearer authorization (Management API key): ManagementAuth
configuration = mmgateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mmgateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mmgateway.ManagementApi(api_client)
    modality = 'modality_example' # str |  (optional)
    status = 'status_example' # str |  (optional)
    key_id = 'key_id_example' # str |  (optional)
    backend = 'backend_example' # str |  (optional)
    offset = 0 # int |  (optional) (default to 0)
    limit = 50 # int |  (optional) (default to 50)

    try:
        # List Tasks
        api_response = api_instance.list_management_tasks(modality=modality, status=status, key_id=key_id, backend=backend, offset=offset, limit=limit)
        print("The response of ManagementApi->list_management_tasks:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagementApi->list_management_tasks: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **modality** | **str**|  | [optional] 
 **status** | **str**|  | [optional] 
 **key_id** | **str**|  | [optional] 
 **backend** | **str**|  | [optional] 
 **offset** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 50]

### Return type

[**ManagementTaskList**](ManagementTaskList.md)

### Authorization

[ManagementAuth](../README.md#ManagementAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**401** | Missing, unknown or expired API key (unauthorized). |  -  |
**404** | Model or task not found. |  -  |
**422** | Validation Error |  -  |
**503** | No usable generation service is configured. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_management_usage**
> ManagementUsageList list_management_usage(key_id=key_id)

List Usage

### Example

* Bearer (Management API key) Authentication (ManagementAuth):

```python
import mmgateway
from mmgateway.models.management_usage_list import ManagementUsageList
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

# Configure Bearer authorization (Management API key): ManagementAuth
configuration = mmgateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mmgateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mmgateway.ManagementApi(api_client)
    key_id = 'key_id_example' # str |  (optional)

    try:
        # List Usage
        api_response = api_instance.list_management_usage(key_id=key_id)
        print("The response of ManagementApi->list_management_usage:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagementApi->list_management_usage: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **key_id** | **str**|  | [optional] 

### Return type

[**ManagementUsageList**](ManagementUsageList.md)

### Authorization

[ManagementAuth](../README.md#ManagementAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**401** | Missing, unknown or expired API key (unauthorized). |  -  |
**404** | Model or task not found. |  -  |
**422** | Validation Error |  -  |
**503** | No usable generation service is configured. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **put_management_backend**
> ManagementConfigResponse put_management_backend(name, managed_backend, if_match=if_match)

Put Backend

### Example

* Bearer (Management API key) Authentication (ManagementAuth):

```python
import mmgateway
from mmgateway.models.managed_backend import ManagedBackend
from mmgateway.models.management_config_response import ManagementConfigResponse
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

# Configure Bearer authorization (Management API key): ManagementAuth
configuration = mmgateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mmgateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mmgateway.ManagementApi(api_client)
    name = 'name_example' # str | 
    managed_backend = mmgateway.ManagedBackend() # ManagedBackend | 
    if_match = 'if_match_example' # str | Current configuration revision (ETag). (optional)

    try:
        # Put Backend
        api_response = api_instance.put_management_backend(name, managed_backend, if_match=if_match)
        print("The response of ManagementApi->put_management_backend:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagementApi->put_management_backend: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**|  | 
 **managed_backend** | [**ManagedBackend**](ManagedBackend.md)|  | 
 **if_match** | **str**| Current configuration revision (ETag). | [optional] 

### Return type

[**ManagementConfigResponse**](ManagementConfigResponse.md)

### Authorization

[ManagementAuth](../README.md#ManagementAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**401** | Missing, unknown or expired API key (unauthorized). |  -  |
**404** | Model or task not found. |  -  |
**412** | Configuration changed; reload before saving. |  -  |
**422** | Validation Error |  -  |
**428** | A current If-Match revision is required. |  -  |
**503** | No usable generation service is configured. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **put_management_key**
> ManagementConfigResponse put_management_key(key_id, managed_key, if_match=if_match)

Put Key

### Example

* Bearer (Management API key) Authentication (ManagementAuth):

```python
import mmgateway
from mmgateway.models.managed_key import ManagedKey
from mmgateway.models.management_config_response import ManagementConfigResponse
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

# Configure Bearer authorization (Management API key): ManagementAuth
configuration = mmgateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mmgateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mmgateway.ManagementApi(api_client)
    key_id = 'key_id_example' # str | 
    managed_key = mmgateway.ManagedKey() # ManagedKey | 
    if_match = 'if_match_example' # str | Current configuration revision (ETag). (optional)

    try:
        # Put Key
        api_response = api_instance.put_management_key(key_id, managed_key, if_match=if_match)
        print("The response of ManagementApi->put_management_key:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagementApi->put_management_key: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **key_id** | **str**|  | 
 **managed_key** | [**ManagedKey**](ManagedKey.md)|  | 
 **if_match** | **str**| Current configuration revision (ETag). | [optional] 

### Return type

[**ManagementConfigResponse**](ManagementConfigResponse.md)

### Authorization

[ManagementAuth](../README.md#ManagementAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**401** | Missing, unknown or expired API key (unauthorized). |  -  |
**404** | Model or task not found. |  -  |
**412** | Configuration changed; reload before saving. |  -  |
**422** | Validation Error |  -  |
**428** | A current If-Match revision is required. |  -  |
**503** | No usable generation service is configured. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **put_management_plugin**
> PluginStore put_management_plugin(plugin_id, plugin_options, if_match=if_match)

Put Plugin

Install a catalog plugin or change its enabled state, config, order or hook policy.

### Example

* Bearer (Management API key) Authentication (ManagementAuth):

```python
import mmgateway
from mmgateway.models.plugin_options import PluginOptions
from mmgateway.models.plugin_store import PluginStore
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

# Configure Bearer authorization (Management API key): ManagementAuth
configuration = mmgateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mmgateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mmgateway.ManagementApi(api_client)
    plugin_id = 'plugin_id_example' # str | 
    plugin_options = mmgateway.PluginOptions() # PluginOptions | 
    if_match = 'if_match_example' # str | Current configuration revision (ETag). (optional)

    try:
        # Put Plugin
        api_response = api_instance.put_management_plugin(plugin_id, plugin_options, if_match=if_match)
        print("The response of ManagementApi->put_management_plugin:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagementApi->put_management_plugin: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **plugin_id** | **str**|  | 
 **plugin_options** | [**PluginOptions**](PluginOptions.md)|  | 
 **if_match** | **str**| Current configuration revision (ETag). | [optional] 

### Return type

[**PluginStore**](PluginStore.md)

### Authorization

[ManagementAuth](../README.md#ManagementAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**401** | Missing, unknown or expired API key (unauthorized). |  -  |
**404** | Model or task not found. |  -  |
**412** | Configuration changed; reload before saving. |  -  |
**422** | Validation Error |  -  |
**428** | A current If-Match revision is required. |  -  |
**503** | No usable generation service is configured. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **put_management_proxy**
> ManagementConfigResponse put_management_proxy(domain, managed_proxy, if_match=if_match)

Put Proxy

### Example

* Bearer (Management API key) Authentication (ManagementAuth):

```python
import mmgateway
from mmgateway.models.managed_proxy import ManagedProxy
from mmgateway.models.management_config_response import ManagementConfigResponse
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

# Configure Bearer authorization (Management API key): ManagementAuth
configuration = mmgateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mmgateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mmgateway.ManagementApi(api_client)
    domain = 'domain_example' # str | 
    managed_proxy = mmgateway.ManagedProxy() # ManagedProxy | 
    if_match = 'if_match_example' # str | Current configuration revision (ETag). (optional)

    try:
        # Put Proxy
        api_response = api_instance.put_management_proxy(domain, managed_proxy, if_match=if_match)
        print("The response of ManagementApi->put_management_proxy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagementApi->put_management_proxy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain** | **str**|  | 
 **managed_proxy** | [**ManagedProxy**](ManagedProxy.md)|  | 
 **if_match** | **str**| Current configuration revision (ETag). | [optional] 

### Return type

[**ManagementConfigResponse**](ManagementConfigResponse.md)

### Authorization

[ManagementAuth](../README.md#ManagementAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**401** | Missing, unknown or expired API key (unauthorized). |  -  |
**404** | Model or task not found. |  -  |
**412** | Configuration changed; reload before saving. |  -  |
**422** | Validation Error |  -  |
**428** | A current If-Match revision is required. |  -  |
**503** | No usable generation service is configured. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **reload_management_plugin**
> PluginStore reload_management_plugin(plugin_id, if_match=if_match)

Reload Plugin

Reload from disk. A failed reload leaves the last working generation active.

### Example

* Bearer (Management API key) Authentication (ManagementAuth):

```python
import mmgateway
from mmgateway.models.plugin_store import PluginStore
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

# Configure Bearer authorization (Management API key): ManagementAuth
configuration = mmgateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mmgateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mmgateway.ManagementApi(api_client)
    plugin_id = 'plugin_id_example' # str | 
    if_match = 'if_match_example' # str | Current configuration revision (ETag). (optional)

    try:
        # Reload Plugin
        api_response = api_instance.reload_management_plugin(plugin_id, if_match=if_match)
        print("The response of ManagementApi->reload_management_plugin:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagementApi->reload_management_plugin: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **plugin_id** | **str**|  | 
 **if_match** | **str**| Current configuration revision (ETag). | [optional] 

### Return type

[**PluginStore**](PluginStore.md)

### Authorization

[ManagementAuth](../README.md#ManagementAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**401** | Missing, unknown or expired API key (unauthorized). |  -  |
**404** | Model or task not found. |  -  |
**412** | Configuration changed; reload before saving. |  -  |
**422** | Validation Error |  -  |
**428** | A current If-Match revision is required. |  -  |
**503** | No usable generation service is configured. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **replace_management_config**
> ManagementConfigResponse replace_management_config(management_config, if_match=if_match)

Replace Config

### Example

* Bearer (Management API key) Authentication (ManagementAuth):

```python
import mmgateway
from mmgateway.models.management_config import ManagementConfig
from mmgateway.models.management_config_response import ManagementConfigResponse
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

# Configure Bearer authorization (Management API key): ManagementAuth
configuration = mmgateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mmgateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mmgateway.ManagementApi(api_client)
    management_config = mmgateway.ManagementConfig() # ManagementConfig | 
    if_match = 'if_match_example' # str | Current configuration revision (ETag). (optional)

    try:
        # Replace Config
        api_response = api_instance.replace_management_config(management_config, if_match=if_match)
        print("The response of ManagementApi->replace_management_config:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagementApi->replace_management_config: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **management_config** | [**ManagementConfig**](ManagementConfig.md)|  | 
 **if_match** | **str**| Current configuration revision (ETag). | [optional] 

### Return type

[**ManagementConfigResponse**](ManagementConfigResponse.md)

### Authorization

[ManagementAuth](../README.md#ManagementAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**401** | Missing, unknown or expired API key (unauthorized). |  -  |
**404** | Model or task not found. |  -  |
**412** | Configuration changed; reload before saving. |  -  |
**422** | Validation Error |  -  |
**428** | A current If-Match revision is required. |  -  |
**503** | No usable generation service is configured. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_management_git_hub_plugin**
> PluginStore update_management_git_hub_plugin(plugin_id, if_match=if_match)

Update Plugin

Re-fetch the installed GitHub ref and activate it only after validation.

### Example

* Bearer (Management API key) Authentication (ManagementAuth):

```python
import mmgateway
from mmgateway.models.plugin_store import PluginStore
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

# Configure Bearer authorization (Management API key): ManagementAuth
configuration = mmgateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mmgateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mmgateway.ManagementApi(api_client)
    plugin_id = 'plugin_id_example' # str | 
    if_match = 'if_match_example' # str | Current configuration revision (ETag). (optional)

    try:
        # Update Plugin
        api_response = api_instance.update_management_git_hub_plugin(plugin_id, if_match=if_match)
        print("The response of ManagementApi->update_management_git_hub_plugin:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagementApi->update_management_git_hub_plugin: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **plugin_id** | **str**|  | 
 **if_match** | **str**| Current configuration revision (ETag). | [optional] 

### Return type

[**PluginStore**](PluginStore.md)

### Authorization

[ManagementAuth](../README.md#ManagementAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**401** | Missing, unknown or expired API key (unauthorized). |  -  |
**404** | Model or task not found. |  -  |
**412** | Configuration changed; reload before saving. |  -  |
**422** | Validation Error |  -  |
**428** | A current If-Match revision is required. |  -  |
**503** | No usable generation service is configured. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

