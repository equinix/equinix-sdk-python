# equinix.services.smartviewv2.SmartViewHierarchyAPIsApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_location_hierarchy**](SmartViewHierarchyAPIsApi.md#get_location_hierarchy) | **GET** /smartview/v1/hierarchy/location | Retrieve the Location Hierarchy
[**get_power_hierarchy**](SmartViewHierarchyAPIsApi.md#get_power_hierarchy) | **GET** /smartview/v1/hierarchy/power | Retrieve the Power Hierarchy


# **get_location_hierarchy**
> List[HierarchyNode] get_location_hierarchy(account_no, ibx=ibx)

Retrieve the Location Hierarchy

This endpoint returns the location hierarchy and provides data for invoking other APIs such as Environmental APIs that require location hierarchy information.


### Example

* Bearer (token generated from /v1/auth/satoken endpoint) Authentication (BearerAuth):

```python
import equinix.services.smartviewv2
from equinix.services.smartviewv2.models.hierarchy_node import HierarchyNode
from equinix.services.smartviewv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.smartviewv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (token generated from /v1/auth/satoken endpoint): BearerAuth
configuration = equinix.services.smartviewv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.smartviewv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.smartviewv2.SmartViewHierarchyAPIsApi(api_client)
    account_no = 'account_no_example' # str | Customer Account Number
    ibx = 'ibx_example' # str | IBX Code (optional)

    try:
        # Retrieve the Location Hierarchy
        api_response = api_instance.get_location_hierarchy(account_no, ibx=ibx)
        print("The response of SmartViewHierarchyAPIsApi->get_location_hierarchy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SmartViewHierarchyAPIsApi->get_location_hierarchy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_no** | **str**| Customer Account Number | 
 **ibx** | **str**| IBX Code | [optional] 

### Return type

[**List[HierarchyNode]**](HierarchyNode.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Location Hierarchy Details |  -  |
**0** | Unexpected error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_power_hierarchy**
> List[PowerHierarchyNode] get_power_hierarchy(account_no, ibx=ibx)

Retrieve the Power Hierarchy

This endpoint returns the power hierarchy and provides data for invoking other APIs such as Power APIs that require power hierarchy information.


### Example

* Bearer (token generated from /v1/auth/satoken endpoint) Authentication (BearerAuth):

```python
import equinix.services.smartviewv2
from equinix.services.smartviewv2.models.power_hierarchy_node import PowerHierarchyNode
from equinix.services.smartviewv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.smartviewv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (token generated from /v1/auth/satoken endpoint): BearerAuth
configuration = equinix.services.smartviewv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.smartviewv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.smartviewv2.SmartViewHierarchyAPIsApi(api_client)
    account_no = 'account_no_example' # str | Customer Account Number
    ibx = 'ibx_example' # str | IBX Code (optional)

    try:
        # Retrieve the Power Hierarchy
        api_response = api_instance.get_power_hierarchy(account_no, ibx=ibx)
        print("The response of SmartViewHierarchyAPIsApi->get_power_hierarchy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SmartViewHierarchyAPIsApi->get_power_hierarchy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_no** | **str**| Customer Account Number | 
 **ibx** | **str**| IBX Code | [optional] 

### Return type

[**List[PowerHierarchyNode]**](PowerHierarchyNode.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Power Hierarchy Details |  -  |
**0** | Unexpected error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

