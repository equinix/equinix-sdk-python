# equinix.services.internetaccessv2.EIAServiceApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_equinix_internet_accessv2**](EIAServiceApi.md#create_equinix_internet_accessv2) | **POST** /internetAccess/v2/services | Creates Equinix Internet Access Service
[**delete_equinix_internet_access**](EIAServiceApi.md#delete_equinix_internet_access) | **DELETE** /internetAccess/v2/services/{serviceId} | Deletes Equinix Internet Access Service
[**get_equinix_internet_access_service_details**](EIAServiceApi.md#get_equinix_internet_access_service_details) | **GET** /internetAccess/v2/services/{serviceId} | Get Equinix Internet Access Service details
[**get_equinix_internet_access_services**](EIAServiceApi.md#get_equinix_internet_access_services) | **POST** /internetAccess/v2/services/search | Get Equinix Internet Access Services
[**update_equinix_internet_access**](EIAServiceApi.md#update_equinix_internet_access) | **PATCH** /internetAccess/v2/services/{serviceId} | Updates Equinix Internet Access Service


# **create_equinix_internet_accessv2**
> ServiceCreateResponse create_equinix_internet_accessv2(service_create_request)

Creates Equinix Internet Access Service

By passing in the appropriate options, you can create Equinix Internet Access Service product. The entire request either succeeds or fails. In case of failure all the changes in the system are rolled back, so the system gets back to its stated before submitting the request


### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.internetaccessv2
from equinix.services.internetaccessv2.models.service_create_request import ServiceCreateRequest
from equinix.services.internetaccessv2.models.service_create_response import ServiceCreateResponse
from equinix.services.internetaccessv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.internetaccessv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.internetaccessv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.internetaccessv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.internetaccessv2.EIAServiceApi(api_client)
    service_create_request = equinix.services.internetaccessv2.ServiceCreateRequest() # ServiceCreateRequest | Options for creating Equinix Internet Access Service product

    try:
        # Creates Equinix Internet Access Service
        api_response = api_instance.create_equinix_internet_accessv2(service_create_request)
        print("The response of EIAServiceApi->create_equinix_internet_accessv2:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EIAServiceApi->create_equinix_internet_accessv2: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_create_request** | [**ServiceCreateRequest**](ServiceCreateRequest.md)| Options for creating Equinix Internet Access Service product | 

### Return type

[**ServiceCreateResponse**](ServiceCreateResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Equinix Internet Access Service Response |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_equinix_internet_access**
> delete_equinix_internet_access(service_id, dry_run=dry_run)

Deletes Equinix Internet Access Service

Delete Equinix Internet Access product by passing the id of the service.
The entire request either succeeds or fails. <font color="red"><sup color="red">Beta</sup></font>


### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.internetaccessv2
from equinix.services.internetaccessv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.internetaccessv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.internetaccessv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.internetaccessv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.internetaccessv2.EIAServiceApi(api_client)
    service_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Service identifier
    dry_run = true # bool | Setting this parameter to true will perform only request validation without actually deleting the service (optional)

    try:
        # Deletes Equinix Internet Access Service
        api_instance.delete_equinix_internet_access(service_id, dry_run=dry_run)
    except Exception as e:
        print("Exception when calling EIAServiceApi->delete_equinix_internet_access: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_id** | **UUID**| Service identifier | 
 **dry_run** | **bool**| Setting this parameter to true will perform only request validation without actually deleting the service | [optional] 

### Return type

void (empty response body)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Accepted deletion request |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_equinix_internet_access_service_details**
> ServiceReadModel get_equinix_internet_access_service_details(service_id)

Get Equinix Internet Access Service details

Get Equinix Internet Access Service details. <font color="red"><sup color="red">Beta</sup></font>

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.internetaccessv2
from equinix.services.internetaccessv2.models.service_read_model import ServiceReadModel
from equinix.services.internetaccessv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.internetaccessv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.internetaccessv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.internetaccessv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.internetaccessv2.EIAServiceApi(api_client)
    service_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Service identifier

    try:
        # Get Equinix Internet Access Service details
        api_response = api_instance.get_equinix_internet_access_service_details(service_id)
        print("The response of EIAServiceApi->get_equinix_internet_access_service_details:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EIAServiceApi->get_equinix_internet_access_service_details: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_id** | **UUID**| Service identifier | 

### Return type

[**ServiceReadModel**](ServiceReadModel.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Equinix Internet Access Service details response |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_equinix_internet_access_services**
> SearchResponse get_equinix_internet_access_services(offset=offset, limit=limit, sort=sort, search_request=search_request)

Get Equinix Internet Access Services

Get Equinix Internet Access Services that match specified criteria. <font color="red"><sup color="red">Beta</sup></font>

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.internetaccessv2
from equinix.services.internetaccessv2.models.search_request import SearchRequest
from equinix.services.internetaccessv2.models.search_response import SearchResponse
from equinix.services.internetaccessv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.internetaccessv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.internetaccessv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.internetaccessv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.internetaccessv2.EIAServiceApi(api_client)
    offset = 20 # float | Search result offset (optional)
    limit = 35 # float | Search result limit (optional)
    sort = '/name,-/type' # str | Search result sorting (optional)
    search_request = equinix.services.internetaccessv2.SearchRequest() # SearchRequest | Search filters (optional)

    try:
        # Get Equinix Internet Access Services
        api_response = api_instance.get_equinix_internet_access_services(offset=offset, limit=limit, sort=sort, search_request=search_request)
        print("The response of EIAServiceApi->get_equinix_internet_access_services:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EIAServiceApi->get_equinix_internet_access_services: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **offset** | **float**| Search result offset | [optional] 
 **limit** | **float**| Search result limit | [optional] 
 **sort** | **str**| Search result sorting | [optional] 
 **search_request** | [**SearchRequest**](SearchRequest.md)| Search filters | [optional] 

### Return type

[**SearchResponse**](SearchResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Equinix Internet Access Viewer response |  -  |
**400** | Invalid input parameter |  -  |
**401** | Unauthenticated |  -  |
**403** | Unauthorized |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_equinix_internet_access**
> ServiceReadModel update_equinix_internet_access(service_id, change_operation_update, dry_run=dry_run)

Updates Equinix Internet Access Service

Updates properties of Equinix Internet Access


### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.internetaccessv2
from equinix.services.internetaccessv2.models.change_operation_update import ChangeOperationUpdate
from equinix.services.internetaccessv2.models.service_read_model import ServiceReadModel
from equinix.services.internetaccessv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.internetaccessv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.internetaccessv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.internetaccessv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.internetaccessv2.EIAServiceApi(api_client)
    service_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Service identifier
    change_operation_update = [equinix.services.internetaccessv2.ChangeOperationUpdate()] # List[ChangeOperationUpdate] | 
    dry_run = true # bool | Setting this parameter to true will perform only request validation without actually updating the service (optional)

    try:
        # Updates Equinix Internet Access Service
        api_response = api_instance.update_equinix_internet_access(service_id, change_operation_update, dry_run=dry_run)
        print("The response of EIAServiceApi->update_equinix_internet_access:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EIAServiceApi->update_equinix_internet_access: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_id** | **UUID**| Service identifier | 
 **change_operation_update** | [**List[ChangeOperationUpdate]**](ChangeOperationUpdate.md)|  | 
 **dry_run** | **bool**| Setting this parameter to true will perform only request validation without actually updating the service | [optional] 

### Return type

[**ServiceReadModel**](ServiceReadModel.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Accepted update request |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

