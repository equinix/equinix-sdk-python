# equinix.services.networkedgev1.DeviceLinkGroupsAndConnectionsApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_device_link_group**](DeviceLinkGroupsAndConnectionsApi.md#create_device_link_group) | **POST** /ne/v1/links | Create Device Link
[**delete_device_link_group_by_uuid**](DeviceLinkGroupsAndConnectionsApi.md#delete_device_link_group_by_uuid) | **DELETE** /ne/v1/links/{uuid} | Delete Device Link By Uuid
[**get_device_link_group_by_uuid**](DeviceLinkGroupsAndConnectionsApi.md#get_device_link_group_by_uuid) | **GET** /ne/v1/links/{uuid} | Get Device Link By Uuid
[**get_device_link_groups**](DeviceLinkGroupsAndConnectionsApi.md#get_device_link_groups) | **GET** /ne/v1/links | Get Device Links
[**update_device_link_group_by_uuid**](DeviceLinkGroupsAndConnectionsApi.md#update_device_link_group_by_uuid) | **PATCH** /ne/v1/links/{uuid} | Update Device Link By Uuid


# **create_device_link_group**
> DeviceLinkGroupResponse create_device_link_group(device_link_group)

Create Device Link

Call this API to create a device link between virtual devices. You can include any devices that are registered and provisioned.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.device_link_group_response import DeviceLinkGroupResponse
from equinix.services.networkedgev1.models.device_link_request import DeviceLinkRequest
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
    api_instance = equinix.services.networkedgev1.DeviceLinkGroupsAndConnectionsApi(api_client)
    device_link_group = equinix.services.networkedgev1.DeviceLinkRequest() # DeviceLinkRequest | New Device Link Group

    try:
        # Create Device Link
        api_response = api_instance.create_device_link_group(device_link_group)
        print("The response of DeviceLinkGroupsAndConnectionsApi->create_device_link_group:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DeviceLinkGroupsAndConnectionsApi->create_device_link_group: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **device_link_group** | [**DeviceLinkRequest**](DeviceLinkRequest.md)| New Device Link Group | 

### Return type

[**DeviceLinkGroupResponse**](DeviceLinkGroupResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Unique ID of the device link group. |  -  |
**400** | Bad request |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_device_link_group_by_uuid**
> delete_device_link_group_by_uuid(uuid)

Delete Device Link By Uuid

This method deletes a device link group. Authorization checks are performed on the users of this API.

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
    api_instance = equinix.services.networkedgev1.DeviceLinkGroupsAndConnectionsApi(api_client)
    uuid = '6ea5a0e4-2bf7-45c2-9aa7-e846a8cd5567' # str | Unique Id of a device link group.

    try:
        # Delete Device Link By Uuid
        api_instance.delete_device_link_group_by_uuid(uuid)
    except Exception as e:
        print("Exception when calling DeviceLinkGroupsAndConnectionsApi->delete_device_link_group_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **uuid** | **str**| Unique Id of a device link group. | 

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
**204** | Request fulfilled. |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_device_link_group_by_uuid**
> DeviceLinkGroup get_device_link_group_by_uuid(uuid)

Get Device Link By Uuid

This API will return a device link by its unique Id. Authorization checks are performed on the users of this API.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.device_link_group import DeviceLinkGroup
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
    api_instance = equinix.services.networkedgev1.DeviceLinkGroupsAndConnectionsApi(api_client)
    uuid = '6ea5a0e4-2bf7-45c2-9aa7-e846a8cd5567' # str | Unique Id of a device link group.

    try:
        # Get Device Link By Uuid
        api_response = api_instance.get_device_link_group_by_uuid(uuid)
        print("The response of DeviceLinkGroupsAndConnectionsApi->get_device_link_group_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DeviceLinkGroupsAndConnectionsApi->get_device_link_group_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **uuid** | **str**| Unique Id of a device link group. | 

### Return type

[**DeviceLinkGroup**](DeviceLinkGroup.md)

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

# **get_device_link_groups**
> GetLinksResponse get_device_link_groups(project_ids=project_ids, metro=metro, virtual_device_uuid=virtual_device_uuid, account_ucm_id=account_ucm_id, group_uuid=group_uuid, group_name=group_name, offset=offset, limit=limit)

Get Device Links

This method returns device links. You can link any two or more devices that are registered and provisioned.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.get_links_response import GetLinksResponse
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
    api_instance = equinix.services.networkedgev1.DeviceLinkGroupsAndConnectionsApi(api_client)
    project_ids = '3da0a663-20d9-4b8f-8c5d-d5cf706840c8' # str | If projectIds are different from default projectIds, must pass a projectIds parameter (optional)
    metro = 'SV' # str | Metro Code (optional)
    virtual_device_uuid = '3da0a663-20d9-4b8f-8c5d-d5cf706840c8' # str | Unique Id of a virtual device. (optional)
    account_ucm_id = '92D27009-EA33-4b60-B4FB-D3C4ED589649' # str | Unique Id of the account. A reseller querying for a customer's link groups can pass the accountUcmId of the customer's account. (optional)
    group_uuid = '3da0a663-20d9-4b8f-8c5d-d5cf706840c8' # str | Unique Id of a link group (optional)
    group_name = 'linkGroup' # str | The name of a link group (optional)
    offset = 0 # int | Specifies where to start a page. (optional) (default to 0)
    limit = 20 # int | Specifies the page size. (optional) (default to 20)

    try:
        # Get Device Links
        api_response = api_instance.get_device_link_groups(project_ids=project_ids, metro=metro, virtual_device_uuid=virtual_device_uuid, account_ucm_id=account_ucm_id, group_uuid=group_uuid, group_name=group_name, offset=offset, limit=limit)
        print("The response of DeviceLinkGroupsAndConnectionsApi->get_device_link_groups:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DeviceLinkGroupsAndConnectionsApi->get_device_link_groups: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_ids** | **str**| If projectIds are different from default projectIds, must pass a projectIds parameter | [optional] 
 **metro** | **str**| Metro Code | [optional] 
 **virtual_device_uuid** | **str**| Unique Id of a virtual device. | [optional] 
 **account_ucm_id** | **str**| Unique Id of the account. A reseller querying for a customer&#39;s link groups can pass the accountUcmId of the customer&#39;s account. | [optional] 
 **group_uuid** | **str**| Unique Id of a link group | [optional] 
 **group_name** | **str**| The name of a link group | [optional] 
 **offset** | **int**| Specifies where to start a page. | [optional] [default to 0]
 **limit** | **int**| Specifies the page size. | [optional] [default to 20]

### Return type

[**GetLinksResponse**](GetLinksResponse.md)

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

# **update_device_link_group_by_uuid**
> update_device_link_group_by_uuid(uuid, device_link_group)

Update Device Link By Uuid

Call this API to update a device link. Authorization checks are performed on the users of this API.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.device_link_request import DeviceLinkRequest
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
    api_instance = equinix.services.networkedgev1.DeviceLinkGroupsAndConnectionsApi(api_client)
    uuid = '6ea5a0e4-2bf7-45c2-9aa7-e846a8cd5567' # str | Unique Id of a device link group.
    device_link_group = equinix.services.networkedgev1.DeviceLinkRequest() # DeviceLinkRequest | Device Link Group

    try:
        # Update Device Link By Uuid
        api_instance.update_device_link_group_by_uuid(uuid, device_link_group)
    except Exception as e:
        print("Exception when calling DeviceLinkGroupsAndConnectionsApi->update_device_link_group_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **uuid** | **str**| Unique Id of a device link group. | 
 **device_link_group** | [**DeviceLinkRequest**](DeviceLinkRequest.md)| Device Link Group | 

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
**204** | Request fulfilled. |  -  |
**400** | Bad Request |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

