# equinix.services.internetaccessv1.EIAServiceApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_equinix_internet_access**](EIAServiceApi.md#create_equinix_internet_access) | **POST** /internetAccess/v1/services | Creates Equinix Internet Access Service
[**delete_equinix_internet_access**](EIAServiceApi.md#delete_equinix_internet_access) | **DELETE** /internetAccess/v1/services/{serviceId} | Deletes Equinix Internet Access Service
[**get_equinix_internet_access_service_details**](EIAServiceApi.md#get_equinix_internet_access_service_details) | **GET** /internetAccess/v1/services/{serviceUuid} | Get Equinix Internet Access Service details
[**get_equinix_internet_access_services**](EIAServiceApi.md#get_equinix_internet_access_services) | **POST** /internetAccess/v1/services/search | Get Equinix Internet Access Services


# **create_equinix_internet_access**
> Service create_equinix_internet_access(service_request)

Creates Equinix Internet Access Service

By passing in the appropriate options, you can create Equinix Internet Access Service product. The entire request either succeeds or fails. In case of failure all the changes in the system are rolled back, so the system gets back to its stated before submitting the request


### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.internetaccessv1
from equinix.services.internetaccessv1.models.service import Service
from equinix.services.internetaccessv1.models.service_request import ServiceRequest
from equinix.services.internetaccessv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.internetaccessv1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.internetaccessv1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.internetaccessv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.internetaccessv1.EIAServiceApi(api_client)
    service_request = equinix.services.internetaccessv1.ServiceRequest() # ServiceRequest | Options for creating Equinix Internet Access Service product 

    try:
        # Creates Equinix Internet Access Service
        api_response = api_instance.create_equinix_internet_access(service_request)
        print("The response of EIAServiceApi->create_equinix_internet_access:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EIAServiceApi->create_equinix_internet_access: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_request** | [**ServiceRequest**](ServiceRequest.md)| Options for creating Equinix Internet Access Service product  | 

### Return type

[**Service**](Service.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Equinix Internet Access Service Response  |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_equinix_internet_access**
> Service delete_equinix_internet_access(service_id, dry_run=dry_run)

Deletes Equinix Internet Access Service

Delete Equinix Internet Access product by passing the id of the service. 
The entire request either succeeds or fails.


### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.internetaccessv1
from equinix.services.internetaccessv1.models.service import Service
from equinix.services.internetaccessv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.internetaccessv1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.internetaccessv1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.internetaccessv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.internetaccessv1.EIAServiceApi(api_client)
    service_id = UUID('919ac898-a4b9-4f9d-b684-aa09ddc65b1b') # UUID | Service identifier
    dry_run = true # bool | Setting this parameter to true will perform only request validation without actually deleting the service (optional)

    try:
        # Deletes Equinix Internet Access Service
        api_response = api_instance.delete_equinix_internet_access(service_id, dry_run=dry_run)
        print("The response of EIAServiceApi->delete_equinix_internet_access:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EIAServiceApi->delete_equinix_internet_access: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_id** | **UUID**| Service identifier | 
 **dry_run** | **bool**| Setting this parameter to true will perform only request validation without actually deleting the service | [optional] 

### Return type

[**Service**](Service.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Equinix Internet Access Service Response  |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_equinix_internet_access_service_details**
> ServiceDetailsResponse get_equinix_internet_access_service_details(service_uuid)

Get Equinix Internet Access Service details

Get Equinix Internet Access Service details.


### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.internetaccessv1
from equinix.services.internetaccessv1.models.service_details_response import ServiceDetailsResponse
from equinix.services.internetaccessv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.internetaccessv1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.internetaccessv1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.internetaccessv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.internetaccessv1.EIAServiceApi(api_client)
    service_uuid = UUID('919ac898-a4b9-4f9d-b684-aa09ddc65b1b') # UUID | Service identifier

    try:
        # Get Equinix Internet Access Service details
        api_response = api_instance.get_equinix_internet_access_service_details(service_uuid)
        print("The response of EIAServiceApi->get_equinix_internet_access_service_details:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EIAServiceApi->get_equinix_internet_access_service_details: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_uuid** | **UUID**| Service identifier | 

### Return type

[**ServiceDetailsResponse**](ServiceDetailsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Equinix Internet Access Service details response |  -  |
**401** | Unauthenticated |  -  |
**404** | Item not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_equinix_internet_access_services**
> SearchResponse get_equinix_internet_access_services(offset=offset, limit=limit, sort=sort, search_request=search_request)

Get Equinix Internet Access Services

Get Equinix Internet Access Services that match specified criteria.


### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.internetaccessv1
from equinix.services.internetaccessv1.models.search_request import SearchRequest
from equinix.services.internetaccessv1.models.search_response import SearchResponse
from equinix.services.internetaccessv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.internetaccessv1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.internetaccessv1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.internetaccessv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.internetaccessv1.EIAServiceApi(api_client)
    offset = 20 # float | Search result offset (optional)
    limit = 35 # float | Search result limit (optional)
    sort = '/name,-/type' # str | Search result sorting (optional)
    search_request = equinix.services.internetaccessv1.SearchRequest() # SearchRequest | Search filters (optional)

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
**403** | Unathorized |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

