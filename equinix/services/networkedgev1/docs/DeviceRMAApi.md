# equinix.services.networkedgev1.DeviceRMAApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_device_rmaby_uuid**](DeviceRMAApi.md#create_device_rmaby_uuid) | **POST** /ne/v1/devices/{virtualDeviceUuid}/rma | Trigger Device RMA


# **create_device_rmaby_uuid**
> create_device_rmaby_uuid(virtual_device_uuid, request)

Trigger Device RMA

Triggers a request to create an RMA of a device. The payload to create an RMA is different for different vendors. You will need to enter a license to create an RMA.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.device_rma_post_request import DeviceRMAPostRequest
from equinix.services.networkedgev1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.networkedgev1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.networkedgev1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.networkedgev1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.networkedgev1.DeviceRMAApi(api_client)
    virtual_device_uuid = '877a3aa2-c49a-4af1-98a6-007424e737ae' # str | Unique ID of a device
    request = equinix.services.networkedgev1.DeviceRMAPostRequest() # DeviceRMAPostRequest | Post RMA request

    try:
        # Trigger Device RMA
        api_instance.create_device_rmaby_uuid(virtual_device_uuid, request)
    except Exception as e:
        print("Exception when calling DeviceRMAApi->create_device_rmaby_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_device_uuid** | **str**| Unique ID of a device | 
 **request** | [**DeviceRMAPostRequest**](DeviceRMAPostRequest.md)| Post RMA request | 

### Return type

void (empty response body)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | You successfully triggered an RMA request. |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

