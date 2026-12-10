# equinix.services.internetaccessv1.ProductAvailabilityApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_ibx**](ProductAvailabilityApi.md#get_ibx) | **GET** /internetAccess/v1/ibxs/{ibx} | Returns requested IBX where EIA is available
[**get_ibxs**](ProductAvailabilityApi.md#get_ibxs) | **GET** /internetAccess/v1/ibxs | Returns IBXs where EIA is available


# **get_ibx**
> Ibx get_ibx(ibx, service_connection_type=service_connection_type, connection_aside_access_point_type=connection_aside_access_point_type)

Returns requested IBX where EIA is available

Get IBX

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.internetaccessv1
from equinix.services.internetaccessv1.models.get_ibx_connection_aside_access_point_type_parameter import GetIbxConnectionAsideAccessPointTypeParameter
from equinix.services.internetaccessv1.models.get_ibx_service_connection_type_parameter import GetIbxServiceConnectionTypeParameter
from equinix.services.internetaccessv1.models.ibx import Ibx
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
    api_instance = equinix.services.internetaccessv1.ProductAvailabilityApi(api_client)
    ibx = 'WA1' # str | Ibx code
    service_connection_type = equinix.services.internetaccessv1.GetIbxServiceConnectionTypeParameter() # GetIbxServiceConnectionTypeParameter | Service connection type (physical, virtual) (optional)
    connection_aside_access_point_type = equinix.services.internetaccessv1.GetIbxConnectionAsideAccessPointTypeParameter() # GetIbxConnectionAsideAccessPointTypeParameter | Service connection access point type. When not provided, COLO type is used by default. (optional)

    try:
        # Returns requested IBX where EIA is available
        api_response = api_instance.get_ibx(ibx, service_connection_type=service_connection_type, connection_aside_access_point_type=connection_aside_access_point_type)
        print("The response of ProductAvailabilityApi->get_ibx:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ProductAvailabilityApi->get_ibx: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ibx** | **str**| Ibx code | 
 **service_connection_type** | [**GetIbxServiceConnectionTypeParameter**](.md)| Service connection type (physical, virtual) | [optional] 
 **connection_aside_access_point_type** | [**GetIbxConnectionAsideAccessPointTypeParameter**](.md)| Service connection access point type. When not provided, COLO type is used by default. | [optional] 

### Return type

[**Ibx**](Ibx.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | List of Metros and IBXs |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_ibxs**
> IbxPage get_ibxs(service_connection_type, offset=offset, limit=limit, connection_aside_access_point_type=connection_aside_access_point_type)

Returns IBXs where EIA is available

Get IBXs

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.internetaccessv1
from equinix.services.internetaccessv1.models.get_ibx_connection_aside_access_point_type_parameter import GetIbxConnectionAsideAccessPointTypeParameter
from equinix.services.internetaccessv1.models.get_ibxs_service_connection_type_parameter import GetIbxsServiceConnectionTypeParameter
from equinix.services.internetaccessv1.models.ibx_page import IbxPage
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
    api_instance = equinix.services.internetaccessv1.ProductAvailabilityApi(api_client)
    service_connection_type = equinix.services.internetaccessv1.GetIbxsServiceConnectionTypeParameter() # GetIbxsServiceConnectionTypeParameter | Service connection type (physical, virtual)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 50 # int | Max number of returned results (optional) (default to 50)
    connection_aside_access_point_type = equinix.services.internetaccessv1.GetIbxConnectionAsideAccessPointTypeParameter() # GetIbxConnectionAsideAccessPointTypeParameter | Service connection access point type. When not provided, COLO type is used by default. (optional)

    try:
        # Returns IBXs where EIA is available
        api_response = api_instance.get_ibxs(service_connection_type, offset=offset, limit=limit, connection_aside_access_point_type=connection_aside_access_point_type)
        print("The response of ProductAvailabilityApi->get_ibxs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ProductAvailabilityApi->get_ibxs: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_connection_type** | [**GetIbxsServiceConnectionTypeParameter**](.md)| Service connection type (physical, virtual) | 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Max number of returned results | [optional] [default to 50]
 **connection_aside_access_point_type** | [**GetIbxConnectionAsideAccessPointTypeParameter**](.md)| Service connection access point type. When not provided, COLO type is used by default. | [optional] 

### Return type

[**IbxPage**](IbxPage.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | List of Metros and IBXs |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

