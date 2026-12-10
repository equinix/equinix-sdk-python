# equinix.services.networkedgev1.VirtualDeviceApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_device_reload_by_uuid**](VirtualDeviceApi.md#create_device_reload_by_uuid) | **POST** /ne/v1/devices/{virtualDeviceUUID}/softReboot | Trigger Virtual Device Soft Reboot
[**create_virtual_device**](VirtualDeviceApi.md#create_virtual_device) | **POST** /ne/v1/devices | Create Virtual Device
[**create_virtual_device_by_uuid**](VirtualDeviceApi.md#create_virtual_device_by_uuid) | **PUT** /ne/v1/devices/{uuid} | Update Device Draft
[**delete_virtual_device_by_uuid**](VirtualDeviceApi.md#delete_virtual_device_by_uuid) | **DELETE** /ne/v1/devices/{uuid} | Delete Virtual Device By Uuid
[**get_device_reload_by_uuid**](VirtualDeviceApi.md#get_device_reload_by_uuid) | **GET** /ne/v1/devices/{virtualDeviceUUID}/softReboot | List Device Reload History By Uuid
[**get_device_upgrade_by_uuid**](VirtualDeviceApi.md#get_device_upgrade_by_uuid) | **GET** /ne/v1/devices/{virtualDeviceUuid}/resourceUpgrade | Get Device Upgrade History
[**get_interface_statistics_by_uuid**](VirtualDeviceApi.md#get_interface_statistics_by_uuid) | **GET** /ne/v1/devices/{virtualDeviceUuid}/interfaces/{interfaceId}/stats | Get Interface Statistics
[**get_virtual_device_by_uuid**](VirtualDeviceApi.md#get_virtual_device_by_uuid) | **GET** /ne/v1/devices/{uuid} | Get Virtual Device By Uuid
[**get_virtual_device_interfaces_by_uuid**](VirtualDeviceApi.md#get_virtual_device_interfaces_by_uuid) | **GET** /ne/v1/devices/{uuid}/interfaces | Get Device Interfaces
[**get_virtual_devices**](VirtualDeviceApi.md#get_virtual_devices) | **GET** /ne/v1/devices | Get Virtual Devices
[**ping_device_by_uuid**](VirtualDeviceApi.md#ping_device_by_uuid) | **GET** /ne/v1/devices/{uuid}/ping | Ping Virtual Device
[**update_additional_bandwidth_by_uuid**](VirtualDeviceApi.md#update_additional_bandwidth_by_uuid) | **PUT** /ne/v1/devices/{uuid}/additionalBandwidths | Update Additional Bandwidth of Virtual Device
[**update_virtual_device_by_uuid**](VirtualDeviceApi.md#update_virtual_device_by_uuid) | **PATCH** /ne/v1/devices/{uuid} | Update Virtual Device By Uuid


# **create_device_reload_by_uuid**
> create_device_reload_by_uuid(virtual_device_uuid)

Trigger Virtual Device Soft Reboot

Triggers the soft reboot of a device. Please send the unique Id of the device as a path parameter.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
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
    api_instance = equinix.services.networkedgev1.VirtualDeviceApi(api_client)
    virtual_device_uuid = '3da0a663-20d9-4b8f-8c5d-d5cf706840c8' # str | Unique ID of a virtual device.

    try:
        # Trigger Virtual Device Soft Reboot
        api_instance.create_device_reload_by_uuid(virtual_device_uuid)
    except Exception as e:
        print("Exception when calling VirtualDeviceApi->create_device_reload_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_device_uuid** | **str**| Unique ID of a virtual device. | 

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
**201** | A request to reboot has been created. |  * Location - URL of the created RMA request. <br>  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_virtual_device**
> VirtualDeviceCreateResponse create_virtual_device(virtual_device, draft=draft, draft_uuid=draft_uuid)

Create Virtual Device

Creates a virtual device. Sub-customers cannot choose the subscription licensing option. To create a device, you must accept the Order Terms. Call Get Order Terms to review the details. If you are creating an Equinix-Configured device, read your vendor's terms by calling Get Vendor Terms.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.virtual_device_create_response import VirtualDeviceCreateResponse
from equinix.services.networkedgev1.models.virtual_device_request import VirtualDeviceRequest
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
    api_instance = equinix.services.networkedgev1.VirtualDeviceApi(api_client)
    virtual_device = equinix.services.networkedgev1.VirtualDeviceRequest() # VirtualDeviceRequest | Create a virtual device (e.g., a router or a firewall)
    draft = False # bool | Whether to save this as a draft. (optional) (default to False)
    draft_uuid = '3da0a663-20d9-4b8f-8c5d-d5cf706840c8' # str | The unique ID of the draft to be promoted to a device. (optional)

    try:
        # Create Virtual Device
        api_response = api_instance.create_virtual_device(virtual_device, draft=draft, draft_uuid=draft_uuid)
        print("The response of VirtualDeviceApi->create_virtual_device:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling VirtualDeviceApi->create_virtual_device: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_device** | [**VirtualDeviceRequest**](VirtualDeviceRequest.md)| Create a virtual device (e.g., a router or a firewall) | 
 **draft** | **bool**| Whether to save this as a draft. | [optional] [default to False]
 **draft_uuid** | **str**| The unique ID of the draft to be promoted to a device. | [optional] 

### Return type

[**VirtualDeviceCreateResponse**](VirtualDeviceCreateResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Request accepted. To check the status of your device, please call Get virtual device {uuid} API. |  -  |
**400** | Bad request |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_virtual_device_by_uuid**
> create_virtual_device_by_uuid(uuid, draft, virtual_device)

Update Device Draft

This API is for updating a virtual device draft <br/>and does not support device update as of now.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.virtual_device_request import VirtualDeviceRequest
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
    api_instance = equinix.services.networkedgev1.VirtualDeviceApi(api_client)
    uuid = '3da0a663-20d9-4b8f-8c5d-d5cf706840c8' # str | Unique Id of a Virtual Device
    draft = true # bool | draft
    virtual_device = equinix.services.networkedgev1.VirtualDeviceRequest() # VirtualDeviceRequest | Update virtual device details

    try:
        # Update Device Draft
        api_instance.create_virtual_device_by_uuid(uuid, draft, virtual_device)
    except Exception as e:
        print("Exception when calling VirtualDeviceApi->create_virtual_device_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **uuid** | **str**| Unique Id of a Virtual Device | 
 **draft** | **bool**| draft | 
 **virtual_device** | [**VirtualDeviceRequest**](VirtualDeviceRequest.md)| Update virtual device details | 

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
**204** | No Content |  -  |
**400** | Bad Request |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_virtual_device_by_uuid**
> delete_virtual_device_by_uuid(uuid, delete_redundant_device=delete_redundant_device, deletion_info=deletion_info)

Delete Virtual Device By Uuid

Delete a virtual device. For some device types (e.g., Palo Alto devices), you also need to provide a deactivation key as a body parameter. For a device pair, the deleteRedundantDevice field must be marked True so we delete both the devices simultaneously.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.virtual_device_delete_request import VirtualDeviceDeleteRequest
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
    api_instance = equinix.services.networkedgev1.VirtualDeviceApi(api_client)
    uuid = '3da0a663-20d9-4b8f-8c5d-d5cf706840c8' # str | Unique Id of a Virtual Device
    delete_redundant_device = False # bool | Optional parameter in case you have a secondary device. As both the primary and secondary devices are deleted simultaneously, this field must be marked True so we delete both the devices simultaneously. (optional) (default to False)
    deletion_info = equinix.services.networkedgev1.VirtualDeviceDeleteRequest() # VirtualDeviceDeleteRequest | deletionInfo (optional)

    try:
        # Delete Virtual Device By Uuid
        api_instance.delete_virtual_device_by_uuid(uuid, delete_redundant_device=delete_redundant_device, deletion_info=deletion_info)
    except Exception as e:
        print("Exception when calling VirtualDeviceApi->delete_virtual_device_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **uuid** | **str**| Unique Id of a Virtual Device | 
 **delete_redundant_device** | **bool**| Optional parameter in case you have a secondary device. As both the primary and secondary devices are deleted simultaneously, this field must be marked True so we delete both the devices simultaneously. | [optional] [default to False]
 **deletion_info** | [**VirtualDeviceDeleteRequest**](VirtualDeviceDeleteRequest.md)| deletionInfo | [optional] 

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
**204** | The deletion is in progress. Call Get virtual device {uuid} API to check the status of your deletion. |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_device_reload_by_uuid**
> GetDeviceReloadResponse get_device_reload_by_uuid(virtual_device_uuid, offset=offset, limit=limit)

List Device Reload History By Uuid

Returns the reload history of a device. Please send the unique Id of the device as a path parameter.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.get_device_reload_response import GetDeviceReloadResponse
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
    api_instance = equinix.services.networkedgev1.VirtualDeviceApi(api_client)
    virtual_device_uuid = '3da0a663-20d9-4b8f-8c5d-d5cf706840c8' # str | Unique ID of a virtual device.
    offset = 0 # int | Specifies where to start a page. It is the starting point of the collection returned from the server. (optional) (default to 0)
    limit = 20 # int | Specifies the page size. (optional) (default to 20)

    try:
        # List Device Reload History By Uuid
        api_response = api_instance.get_device_reload_by_uuid(virtual_device_uuid, offset=offset, limit=limit)
        print("The response of VirtualDeviceApi->get_device_reload_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling VirtualDeviceApi->get_device_reload_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_device_uuid** | **str**| Unique ID of a virtual device. | 
 **offset** | **int**| Specifies where to start a page. It is the starting point of the collection returned from the server. | [optional] [default to 0]
 **limit** | **int**| Specifies the page size. | [optional] [default to 20]

### Return type

[**GetDeviceReloadResponse**](GetDeviceReloadResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_device_upgrade_by_uuid**
> GetDeviceUpgradeResponse get_device_upgrade_by_uuid(virtual_device_uuid, offset=offset, limit=limit)

Get Device Upgrade History

Returns the upgrade history of a device. Please send the unique Id of the device as a path parameter.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.get_device_upgrade_response import GetDeviceUpgradeResponse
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
    api_instance = equinix.services.networkedgev1.VirtualDeviceApi(api_client)
    virtual_device_uuid = '3da0a663-20d9-4b8f-8c5d-d5cf706840c8' # str | Unique ID of a virtual device.
    offset = 0 # int | Specifies where to start a page. It is the starting point of the collection returned from the server. (optional) (default to 0)
    limit = 20 # int | Specifies the page size. (optional) (default to 20)

    try:
        # Get Device Upgrade History
        api_response = api_instance.get_device_upgrade_by_uuid(virtual_device_uuid, offset=offset, limit=limit)
        print("The response of VirtualDeviceApi->get_device_upgrade_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling VirtualDeviceApi->get_device_upgrade_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_device_uuid** | **str**| Unique ID of a virtual device. | 
 **offset** | **int**| Specifies where to start a page. It is the starting point of the collection returned from the server. | [optional] [default to 0]
 **limit** | **int**| Specifies the page size. | [optional] [default to 20]

### Return type

[**GetDeviceUpgradeResponse**](GetDeviceUpgradeResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_interface_statistics_by_uuid**
> InterfaceStatsObject get_interface_statistics_by_uuid(virtual_device_uuid, interface_id, start_date_time=start_date_time, end_date_time=end_date_time)

Get Interface Statistics

Returns the throughput statistics of a device interface. Pass the unique Id of the device and the interface Id as path parameters.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.interface_stats_object import InterfaceStatsObject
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
    api_instance = equinix.services.networkedgev1.VirtualDeviceApi(api_client)
    virtual_device_uuid = '3da0a663-20d9-4b8f-8c5d-d5cf706840c8' # str | Unique Id of a device
    interface_id = '1' # str | Interface Id
    start_date_time = '2023-11-10T19:06:06Z' # datetime | Start time of the duration for which you want stats. (YYYY-MM-DDThh:mm:ssZ) (optional)
    end_date_time = '2023-11-17T19:06:06Z' # datetime | End time of the duration for which you want stats. (YYYY-MM-DDThh:mm:ssZ) (optional)

    try:
        # Get Interface Statistics
        api_response = api_instance.get_interface_statistics_by_uuid(virtual_device_uuid, interface_id, start_date_time=start_date_time, end_date_time=end_date_time)
        print("The response of VirtualDeviceApi->get_interface_statistics_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling VirtualDeviceApi->get_interface_statistics_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_device_uuid** | **str**| Unique Id of a device | 
 **interface_id** | **str**| Interface Id | 
 **start_date_time** | **datetime**| Start time of the duration for which you want stats. (YYYY-MM-DDThh:mm:ssZ) | [optional] 
 **end_date_time** | **datetime**| End time of the duration for which you want stats. (YYYY-MM-DDThh:mm:ssZ) | [optional] 

### Return type

[**InterfaceStatsObject**](InterfaceStatsObject.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success |  -  |
**404** | Resource Not found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_virtual_device_by_uuid**
> VirtualDeviceDetailsResponse get_virtual_device_by_uuid(uuid)

Get Virtual Device By Uuid

Returns the virtual device details of an existing device on the Network Edge platform. You must provide the unique ID of the existing device as a path parameter.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.virtual_device_details_response import VirtualDeviceDetailsResponse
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
    api_instance = equinix.services.networkedgev1.VirtualDeviceApi(api_client)
    uuid = '3da0a663-20d9-4b8f-8c5d-d5cf706840c8' # str | uuid

    try:
        # Get Virtual Device By Uuid
        api_response = api_instance.get_virtual_device_by_uuid(uuid)
        print("The response of VirtualDeviceApi->get_virtual_device_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling VirtualDeviceApi->get_virtual_device_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **uuid** | **str**| uuid | 

### Return type

[**VirtualDeviceDetailsResponse**](VirtualDeviceDetailsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_virtual_device_interfaces_by_uuid**
> List[InterfaceBasicInfoResponse] get_virtual_device_interfaces_by_uuid(uuid)

Get Device Interfaces

Returns the status of the interfaces of a device. You must pass the unique Id of the device as a path parameter.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.interface_basic_info_response import InterfaceBasicInfoResponse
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
    api_instance = equinix.services.networkedgev1.VirtualDeviceApi(api_client)
    uuid = '3da0a663-20d9-4b8f-8c5d-d5cf706840c8' # str | uuid

    try:
        # Get Device Interfaces
        api_response = api_instance.get_virtual_device_interfaces_by_uuid(uuid)
        print("The response of VirtualDeviceApi->get_virtual_device_interfaces_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling VirtualDeviceApi->get_virtual_device_interfaces_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **uuid** | **str**| uuid | 

### Return type

[**List[InterfaceBasicInfoResponse]**](InterfaceBasicInfoResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success |  -  |
**404** | Resource Not found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_virtual_devices**
> GetDevicesResponse get_virtual_devices(offset=offset, limit=limit, metro_code=metro_code, status=status, show_only_sub_customer_devices=show_only_sub_customer_devices, account_ucm_id=account_ucm_id, search_text=search_text, sort=sort, project_ids=project_ids)

Get Virtual Devices

Returns all virtual devices available on the Network Edge platform.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.get_devices_response import GetDevicesResponse
from equinix.services.networkedgev1.models.get_virtual_devices_status_parameter import GetVirtualDevicesStatusParameter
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
    api_instance = equinix.services.networkedgev1.VirtualDeviceApi(api_client)
    offset = 0 # int | Specifies where to start a page. It is the starting point of the collection returned from the server. (optional) (default to 0)
    limit = 20 # int | Specifies the page size. (optional) (default to 20)
    metro_code = 'SV' # str | Two-letter metro code. (optional)
    status = equinix.services.networkedgev1.GetVirtualDevicesStatusParameter() # GetVirtualDevicesStatusParameter | The status of the device. (optional)
    show_only_sub_customer_devices = false # bool | Resellers may mark this Yes to see sub customer devices. (optional)
    account_ucm_id = '123456' # str | Unique ID of the account. (optional)
    search_text = 'My-Device' # str | Enter text to fetch only matching device names (optional)
    sort = ['[\"name\"]'] # List[str] | Sorts the output based on field names. (optional)
    project_ids = '3da0a663-20d9-4b8f-8c5d-d5cf706840c8' # str | If projectIds are different from default projectIds, must pass a projectIds parameter (optional)

    try:
        # Get Virtual Devices
        api_response = api_instance.get_virtual_devices(offset=offset, limit=limit, metro_code=metro_code, status=status, show_only_sub_customer_devices=show_only_sub_customer_devices, account_ucm_id=account_ucm_id, search_text=search_text, sort=sort, project_ids=project_ids)
        print("The response of VirtualDeviceApi->get_virtual_devices:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling VirtualDeviceApi->get_virtual_devices: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **offset** | **int**| Specifies where to start a page. It is the starting point of the collection returned from the server. | [optional] [default to 0]
 **limit** | **int**| Specifies the page size. | [optional] [default to 20]
 **metro_code** | **str**| Two-letter metro code. | [optional] 
 **status** | [**GetVirtualDevicesStatusParameter**](.md)| The status of the device. | [optional] 
 **show_only_sub_customer_devices** | **bool**| Resellers may mark this Yes to see sub customer devices. | [optional] 
 **account_ucm_id** | **str**| Unique ID of the account. | [optional] 
 **search_text** | **str**| Enter text to fetch only matching device names | [optional] 
 **sort** | [**List[str]**](str.md)| Sorts the output based on field names. | [optional] 
 **project_ids** | **str**| If projectIds are different from default projectIds, must pass a projectIds parameter | [optional] 

### Return type

[**GetDevicesResponse**](GetDevicesResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ping_device_by_uuid**
> PingResponse ping_device_by_uuid(uuid)

Ping Virtual Device

Pings a virtual device to ensure it's reachable. At this point, you can only ping a few SELF-CONFIGURED devices.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.ping_response import PingResponse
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
    api_instance = equinix.services.networkedgev1.VirtualDeviceApi(api_client)
    uuid = '3da0a663-20d9-4b8f-8c5d-d5cf706840c8' # str | Virtual Device unique Id

    try:
        # Ping Virtual Device
        api_response = api_instance.ping_device_by_uuid(uuid)
        print("The response of VirtualDeviceApi->ping_device_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling VirtualDeviceApi->ping_device_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **uuid** | **str**| Virtual Device unique Id | 

### Return type

[**PingResponse**](PingResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The device is reachable. |  -  |
**400** | Bad Request |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_additional_bandwidth_by_uuid**
> update_additional_bandwidth_by_uuid(uuid, request)

Update Additional Bandwidth of Virtual Device

You can use this method to change or add additional bandwidth to a virtual device.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.additional_bandwidth_request import AdditionalBandwidthRequest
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
    api_instance = equinix.services.networkedgev1.VirtualDeviceApi(api_client)
    uuid = '3da0a663-20d9-4b8f-8c5d-d5cf706840c8' # str | The unique Id of a virtual device
    request = equinix.services.networkedgev1.AdditionalBandwidthRequest() # AdditionalBandwidthRequest | Additional Bandwidth

    try:
        # Update Additional Bandwidth of Virtual Device
        api_instance.update_additional_bandwidth_by_uuid(uuid, request)
    except Exception as e:
        print("Exception when calling VirtualDeviceApi->update_additional_bandwidth_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **uuid** | **str**| The unique Id of a virtual device | 
 **request** | [**AdditionalBandwidthRequest**](AdditionalBandwidthRequest.md)| Additional Bandwidth | 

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
**204** | No Content |  -  |
**400** | Bad Request |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_virtual_device_by_uuid**
> update_virtual_device_by_uuid(uuid, virtual_device_update_request_dto)

Update Virtual Device By Uuid

Updates certain fields of a virtual device. You can only update the name, term length, status, and notification list of a virtual device.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.virtual_device_internal_patch_request import VirtualDeviceInternalPatchRequest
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
    api_instance = equinix.services.networkedgev1.VirtualDeviceApi(api_client)
    uuid = '3da0a663-20d9-4b8f-8c5d-d5cf706840c8' # str | Unique Id of a Virtual Device
    virtual_device_update_request_dto = equinix.services.networkedgev1.VirtualDeviceInternalPatchRequest() # VirtualDeviceInternalPatchRequest | 

    try:
        # Update Virtual Device By Uuid
        api_instance.update_virtual_device_by_uuid(uuid, virtual_device_update_request_dto)
    except Exception as e:
        print("Exception when calling VirtualDeviceApi->update_virtual_device_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **uuid** | **str**| Unique Id of a Virtual Device | 
 **virtual_device_update_request_dto** | [**VirtualDeviceInternalPatchRequest**](VirtualDeviceInternalPatchRequest.md)|  | 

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
**204** | The request was successfully processed. |  -  |
**400** | Bad Request |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

