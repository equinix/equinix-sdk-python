# equinix.services.internetaccessv2.ProductAvailabilityApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_ibxs**](ProductAvailabilityApi.md#get_ibxs) | **GET** /internetAccess/v2/ibxs | Returns IBXs where EIA is available


# **get_ibxs**
> IbxPage get_ibxs(service_connection_type, offset=offset, limit=limit, connection_aside_access_point_type=connection_aside_access_point_type, asset_type=asset_type)

Returns IBXs where EIA is available

Get IBXs

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.internetaccessv2
from equinix.services.internetaccessv2.models.connection_type import ConnectionType
from equinix.services.internetaccessv2.models.get_ibxs_asset_type_parameter import GetIbxsAssetTypeParameter
from equinix.services.internetaccessv2.models.get_ibxs_connection_aside_access_point_type_parameter import GetIbxsConnectionAsideAccessPointTypeParameter
from equinix.services.internetaccessv2.models.ibx_page import IbxPage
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
    api_instance = equinix.services.internetaccessv2.ProductAvailabilityApi(api_client)
    service_connection_type = equinix.services.internetaccessv2.ConnectionType() # ConnectionType | Service connection type (physical, virtual)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 50 # int | Max number of returned results (optional) (default to 50)
    connection_aside_access_point_type = equinix.services.internetaccessv2.GetIbxsConnectionAsideAccessPointTypeParameter() # GetIbxsConnectionAsideAccessPointTypeParameter | Service connection access point type. When not provided, COLO type is used by default. (optional)
    asset_type = equinix.services.internetaccessv2.GetIbxsAssetTypeParameter() # GetIbxsAssetTypeParameter | Specifies the type of an asset the user must have in the IBX (optional)

    try:
        # Returns IBXs where EIA is available
        api_response = api_instance.get_ibxs(service_connection_type, offset=offset, limit=limit, connection_aside_access_point_type=connection_aside_access_point_type, asset_type=asset_type)
        print("The response of ProductAvailabilityApi->get_ibxs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ProductAvailabilityApi->get_ibxs: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_connection_type** | [**ConnectionType**](.md)| Service connection type (physical, virtual) | 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Max number of returned results | [optional] [default to 50]
 **connection_aside_access_point_type** | [**GetIbxsConnectionAsideAccessPointTypeParameter**](.md)| Service connection access point type. When not provided, COLO type is used by default. | [optional] 
 **asset_type** | [**GetIbxsAssetTypeParameter**](.md)| Specifies the type of an asset the user must have in the IBX | [optional] 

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
**404** | Not found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

