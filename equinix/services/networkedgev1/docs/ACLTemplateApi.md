# equinix.services.networkedgev1.ACLTemplateApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_device_acl_template**](ACLTemplateApi.md#create_device_acl_template) | **POST** /ne/v1/aclTemplates | Create ACL Template
[**create_device_templatesby_uuid**](ACLTemplateApi.md#create_device_templatesby_uuid) | **POST** /ne/v1/devices/{virtualDeviceUuid}/acl | Add ACL to Virtual Device
[**delete_device_aclby_uuid**](ACLTemplateApi.md#delete_device_aclby_uuid) | **DELETE** /ne/v1/aclTemplates/{uuid} | Delete ACL template By Uuid
[**get_device_acl_template**](ACLTemplateApi.md#get_device_acl_template) | **GET** /ne/v1/aclTemplates | Get ACL Templates
[**get_device_template_by_uuid**](ACLTemplateApi.md#get_device_template_by_uuid) | **GET** /ne/v1/aclTemplates/{uuid} | Get ACL Template By Uuid
[**get_device_templates_by_uuid**](ACLTemplateApi.md#get_device_templates_by_uuid) | **GET** /ne/v1/devices/{virtualDeviceUuid}/acl | Get ACL of Virtual Device
[**update_device_acl_template_by_uuid**](ACLTemplateApi.md#update_device_acl_template_by_uuid) | **PUT** /ne/v1/aclTemplates/{uuid} | Update ACL Template By Uuid
[**update_device_templatesby_uuid**](ACLTemplateApi.md#update_device_templatesby_uuid) | **PATCH** /ne/v1/devices/{virtualDeviceUuid}/acl | Update ACL of Virtual Device


# **create_device_acl_template**
> VirtualDeviceCreateResponse create_device_acl_template(acl_template_request, account_ucm_id=account_ucm_id)

Create ACL Template

Creates ACL templates. You can find the unique ID of the ACL template in the location header.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.device_acl_template_request import DeviceACLTemplateRequest
from equinix.services.networkedgev1.models.virtual_device_create_response import VirtualDeviceCreateResponse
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
    api_instance = equinix.services.networkedgev1.ACLTemplateApi(api_client)
    acl_template_request = equinix.services.networkedgev1.DeviceACLTemplateRequest() # DeviceACLTemplateRequest | Creates an ACL template.
    account_ucm_id = '92D27009-EA33-4b60-B4FB-D3C4ED589649' # str | A reseller creating an ACL template for a customer can pass the accountUcmId of the customer. (optional)

    try:
        # Create ACL Template
        api_response = api_instance.create_device_acl_template(acl_template_request, account_ucm_id=account_ucm_id)
        print("The response of ACLTemplateApi->create_device_acl_template:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ACLTemplateApi->create_device_acl_template: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **acl_template_request** | [**DeviceACLTemplateRequest**](DeviceACLTemplateRequest.md)| Creates an ACL template. | 
 **account_ucm_id** | **str**| A reseller creating an ACL template for a customer can pass the accountUcmId of the customer. | [optional] 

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
**201** | ACL template created. The response is the unique ID of the ACL template. |  -  |
**400** | Bad request |  -  |
**404** | Resource Not found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_device_templatesby_uuid**
> create_device_templatesby_uuid(virtual_device_uuid, acl_template_request, account_ucm_id=account_ucm_id)

Add ACL to Virtual Device

Updates the details of ACL templates associated with a device. You must provide the unique ID of an existing virtual device as a path parameter.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.update_device_acl_template_request import UpdateDeviceACLTemplateRequest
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
    api_instance = equinix.services.networkedgev1.ACLTemplateApi(api_client)
    virtual_device_uuid = '3da0a663-20d9-4b8f-8c5d-d5cf706840c8' # str | Unique Id of a virtual device.
    acl_template_request = equinix.services.networkedgev1.UpdateDeviceACLTemplateRequest() # UpdateDeviceACLTemplateRequest | Update the ACL of a device.
    account_ucm_id = '92D27009-EA33-4b60-B4FB-D3C4ED589649' # str | A reseller updating a device ACL template for a customer can pass the accountUcmId of the customer. (optional)

    try:
        # Add ACL to Virtual Device
        api_instance.create_device_templatesby_uuid(virtual_device_uuid, acl_template_request, account_ucm_id=account_ucm_id)
    except Exception as e:
        print("Exception when calling ACLTemplateApi->create_device_templatesby_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_device_uuid** | **str**| Unique Id of a virtual device. | 
 **acl_template_request** | [**UpdateDeviceACLTemplateRequest**](UpdateDeviceACLTemplateRequest.md)| Update the ACL of a device. | 
 **account_ucm_id** | **str**| A reseller updating a device ACL template for a customer can pass the accountUcmId of the customer. | [optional] 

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
**204** | Successfully updated |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_device_aclby_uuid**
> delete_device_aclby_uuid(uuid, account_ucm_id=account_ucm_id)

Delete ACL template By Uuid

Deletes an ACL template. You must provide the unique Id of the ACL template as a path parameter.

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
    api_instance = equinix.services.networkedgev1.ACLTemplateApi(api_client)
    uuid = 'be7ef79e-31e7-4769-be5b-e192496f48aa' # str | Unique ID of an ACL template
    account_ucm_id = '92D27009-EA33-4b60-B4FB-D3C4ED589649' # str | A reseller deleting an ACL template for a customer must pass the accountUcmId of the customer. (optional)

    try:
        # Delete ACL template By Uuid
        api_instance.delete_device_aclby_uuid(uuid, account_ucm_id=account_ucm_id)
    except Exception as e:
        print("Exception when calling ACLTemplateApi->delete_device_aclby_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **uuid** | **str**| Unique ID of an ACL template | 
 **account_ucm_id** | **str**| A reseller deleting an ACL template for a customer must pass the accountUcmId of the customer. | [optional] 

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
**204** | The deletion is in progress. |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_device_acl_template**
> GetACLTemplateResponse get_device_acl_template(offset=offset, limit=limit, account_ucm_id=account_ucm_id, project_ids=project_ids)

Get ACL Templates

Returns all ACL templates. The ACL templates list the networks that require access to the device.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.get_acl_template_response import GetACLTemplateResponse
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
    api_instance = equinix.services.networkedgev1.ACLTemplateApi(api_client)
    offset = 0 # int | Specifies where to start a page. It is the starting point of the collection returned from the server. (optional) (default to 0)
    limit = 20 # int | Specifies the page size. (optional) (default to 20)
    account_ucm_id = '92D27009-EA33-4b60-B4FB-D3C4ED589649' # str | Unique ID of the account. A reseller querying for the ACLs of a customer should input the accountUcmId of the customer. (optional)
    project_ids = '3da0a663-20d9-4b8f-8c5d-d5cf706840c8' # str | If projectIds are different from default projectIds, must pass a projectIds parameter (optional)

    try:
        # Get ACL Templates
        api_response = api_instance.get_device_acl_template(offset=offset, limit=limit, account_ucm_id=account_ucm_id, project_ids=project_ids)
        print("The response of ACLTemplateApi->get_device_acl_template:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ACLTemplateApi->get_device_acl_template: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **offset** | **int**| Specifies where to start a page. It is the starting point of the collection returned from the server. | [optional] [default to 0]
 **limit** | **int**| Specifies the page size. | [optional] [default to 20]
 **account_ucm_id** | **str**| Unique ID of the account. A reseller querying for the ACLs of a customer should input the accountUcmId of the customer. | [optional] 
 **project_ids** | **str**| If projectIds are different from default projectIds, must pass a projectIds parameter | [optional] 

### Return type

[**GetACLTemplateResponse**](GetACLTemplateResponse.md)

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

# **get_device_template_by_uuid**
> ACLTemplateDetailsResponse get_device_template_by_uuid(uuid)

Get ACL Template By Uuid

Returns details of any existing template. You must provide the unique ID of an existing template as a path parameter.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.acl_template_details_response import ACLTemplateDetailsResponse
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
    api_instance = equinix.services.networkedgev1.ACLTemplateApi(api_client)
    uuid = 'be7ef79e-31e7-4769-be5b-e192496f48aa' # str | Unique Id of an ACL template

    try:
        # Get ACL Template By Uuid
        api_response = api_instance.get_device_template_by_uuid(uuid)
        print("The response of ACLTemplateApi->get_device_template_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ACLTemplateApi->get_device_template_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **uuid** | **str**| Unique Id of an ACL template | 

### Return type

[**ACLTemplateDetailsResponse**](ACLTemplateDetailsResponse.md)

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

# **get_device_templates_by_uuid**
> InitialDeviceACLResponse get_device_templates_by_uuid(virtual_device_uuid)

Get ACL of Virtual Device

Returns the details of ACL templates associated with a device. You must provide the unique ID of an existing virtual device as a path parameter.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.initial_device_acl_response import InitialDeviceACLResponse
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
    api_instance = equinix.services.networkedgev1.ACLTemplateApi(api_client)
    virtual_device_uuid = '3da0a663-20d9-4b8f-8c5d-d5cf706840c8' # str | Unique Id of a virtual device.

    try:
        # Get ACL of Virtual Device
        api_response = api_instance.get_device_templates_by_uuid(virtual_device_uuid)
        print("The response of ACLTemplateApi->get_device_templates_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ACLTemplateApi->get_device_templates_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_device_uuid** | **str**| Unique Id of a virtual device. | 

### Return type

[**InitialDeviceACLResponse**](InitialDeviceACLResponse.md)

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

# **update_device_acl_template_by_uuid**
> update_device_acl_template_by_uuid(uuid, acl_template_request, account_ucm_id=account_ucm_id)

Update ACL Template By Uuid

Updates an ACL template. You must pass the unique Id of the ACL template as a path parameter.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.device_acl_template_request import DeviceACLTemplateRequest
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
    api_instance = equinix.services.networkedgev1.ACLTemplateApi(api_client)
    uuid = 'be7ef79e-31e7-4769-be5b-e192496f48aa' # str | Unique ID of an ACL template
    acl_template_request = equinix.services.networkedgev1.DeviceACLTemplateRequest() # DeviceACLTemplateRequest | Update an ACL template.
    account_ucm_id = '92D27009-EA33-4b60-B4FB-D3C4ED589649' # str | A reseller updating an ACL template for a customer must pass the accountUcmId of the customer. (optional)

    try:
        # Update ACL Template By Uuid
        api_instance.update_device_acl_template_by_uuid(uuid, acl_template_request, account_ucm_id=account_ucm_id)
    except Exception as e:
        print("Exception when calling ACLTemplateApi->update_device_acl_template_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **uuid** | **str**| Unique ID of an ACL template | 
 **acl_template_request** | [**DeviceACLTemplateRequest**](DeviceACLTemplateRequest.md)| Update an ACL template. | 
 **account_ucm_id** | **str**| A reseller updating an ACL template for a customer must pass the accountUcmId of the customer. | [optional] 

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
**400** | Bad request |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_device_templatesby_uuid**
> update_device_templatesby_uuid(virtual_device_uuid, acl_template_request, account_ucm_id=account_ucm_id)

Update ACL of Virtual Device

Updates or removes the details of ACL templates associated with a device. You must provide the unique ID of an existing virtual device as a path parameter.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.update_device_acl_template_request import UpdateDeviceACLTemplateRequest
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
    api_instance = equinix.services.networkedgev1.ACLTemplateApi(api_client)
    virtual_device_uuid = '3da0a663-20d9-4b8f-8c5d-d5cf706840c8' # str | Unique Id of a virtual device.
    acl_template_request = equinix.services.networkedgev1.UpdateDeviceACLTemplateRequest() # UpdateDeviceACLTemplateRequest | Update the ACL of a device.
    account_ucm_id = '92D27009-EA33-4b60-B4FB-D3C4ED589649' # str | A reseller updating a device ACL template for a customer can pass the accountUcmId of the customer. (optional)

    try:
        # Update ACL of Virtual Device
        api_instance.update_device_templatesby_uuid(virtual_device_uuid, acl_template_request, account_ucm_id=account_ucm_id)
    except Exception as e:
        print("Exception when calling ACLTemplateApi->update_device_templatesby_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_device_uuid** | **str**| Unique Id of a virtual device. | 
 **acl_template_request** | [**UpdateDeviceACLTemplateRequest**](UpdateDeviceACLTemplateRequest.md)| Update the ACL of a device. | 
 **account_ucm_id** | **str**| A reseller updating a device ACL template for a customer can pass the accountUcmId of the customer. | [optional] 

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
**204** | Successfully updated |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

