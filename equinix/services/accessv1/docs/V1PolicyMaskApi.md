# equinix.services.accessv1.V1PolicyMaskApi

All URIs are relative to *https://access.eqix.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_policy_mask**](V1PolicyMaskApi.md#create_policy_mask) | **POST** /v1/projects/{projectId}/policyMasks | Create Policy Mask
[**delete_policy_mask**](V1PolicyMaskApi.md#delete_policy_mask) | **DELETE** /v1/projects/{projectId}/policyMasks/{policyMaskId} | Delete Policy Mask
[**disable_policy_mask**](V1PolicyMaskApi.md#disable_policy_mask) | **POST** /v1/projects/{projectId}/policyMasks/{policyMaskId}/disable | Disable Policy Mask
[**enable_policy_mask**](V1PolicyMaskApi.md#enable_policy_mask) | **POST** /v1/projects/{projectId}/policyMasks/{policyMaskId}/enable | Enable Policy Mask
[**get_policy_mask**](V1PolicyMaskApi.md#get_policy_mask) | **GET** /v1/projects/{projectId}/policyMasks/{policyMaskId} | Get Policy Mask
[**list_policy_masks**](V1PolicyMaskApi.md#list_policy_masks) | **GET** /v1/projects/{projectId}/policyMasks | List Policy Masks
[**update_policy_mask**](V1PolicyMaskApi.md#update_policy_mask) | **PATCH** /v1/projects/{projectId}/policyMasks/{policyMaskId} | Update Policy Mask


# **create_policy_mask**
> PolicyMask create_policy_mask(project_id, create_policy_mask_body)

Create Policy Mask

Allows a project admin to create a project-scoped policy mask. The mask controls which
   managed policies and managed permission sets are available within this project.
   Access is controlled by the project.

The auth token's access policy must allow `action:use/createPolicyMask`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.create_policy_mask_body import CreatePolicyMaskBody
from equinix.services.accessv1.models.policy_mask import PolicyMask
from equinix.services.accessv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://access.eqix.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.accessv1.Configuration(
    host = "https://access.eqix.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): bearerAuth
configuration = equinix.services.accessv1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.accessv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.accessv1.V1PolicyMaskApi(api_client)
    project_id = 'project_id_example' # str | Globally unique identifier of a project. Callers may URL encode this value.
    create_policy_mask_body = equinix.services.accessv1.CreatePolicyMaskBody() # CreatePolicyMaskBody | 

    try:
        # Create Policy Mask
        api_response = api_instance.create_policy_mask(project_id, create_policy_mask_body)
        print("The response of V1PolicyMaskApi->create_policy_mask:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1PolicyMaskApi->create_policy_mask: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **str**| Globally unique identifier of a project. Callers may URL encode this value. | 
 **create_policy_mask_body** | [**CreatePolicyMaskBody**](CreatePolicyMaskBody.md)|  | 

### Return type

[**PolicyMask**](PolicyMask.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success |  -  |
**400** | Invalid input |  -  |
**500** | Internal server error |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_policy_mask**
> delete_policy_mask(project_id, policy_mask_id, last_rev_body)

Delete Policy Mask

Allows a user to delete a project-scoped policy mask. The mask must be disabled first.
   Access is controlled by the mask.

The auth token's access policy must allow `action:use/deletePolicyMask`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.last_rev_body import LastRevBody
from equinix.services.accessv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://access.eqix.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.accessv1.Configuration(
    host = "https://access.eqix.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): bearerAuth
configuration = equinix.services.accessv1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.accessv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.accessv1.V1PolicyMaskApi(api_client)
    project_id = equinix.services.accessv1.ListGrantsProjectIdParameter() # ListGrantsProjectIdParameter | Globally unique identifier of a project. Callers may URL encode this value. Use `*` here to indicate that policyMaskId is an ERN.
    policy_mask_id = equinix.services.accessv1.DisablePolicyMaskPolicyMaskIdParameter() # DisablePolicyMaskPolicyMaskIdParameter | Uniquely identifies a policy mask globally or within a governing project. Callers may URL encode this value. When passing an ERN, callers *must* URL encode this value.
    last_rev_body = equinix.services.accessv1.LastRevBody() # LastRevBody | 

    try:
        # Delete Policy Mask
        api_instance.delete_policy_mask(project_id, policy_mask_id, last_rev_body)
    except Exception as e:
        print("Exception when calling V1PolicyMaskApi->delete_policy_mask: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | [**ListGrantsProjectIdParameter**](.md)| Globally unique identifier of a project. Callers may URL encode this value. Use &#x60;*&#x60; here to indicate that policyMaskId is an ERN. | 
 **policy_mask_id** | [**DisablePolicyMaskPolicyMaskIdParameter**](.md)| Uniquely identifies a policy mask globally or within a governing project. Callers may URL encode this value. When passing an ERN, callers *must* URL encode this value. | 
 **last_rev_body** | [**LastRevBody**](LastRevBody.md)|  | 

### Return type

void (empty response body)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Success |  -  |
**400** | Invalid input |  -  |
**500** | Internal server error |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **disable_policy_mask**
> PolicyMask disable_policy_mask(project_id, policy_mask_id, last_rev_body)

Disable Policy Mask

Allows a user to disable a project-scoped policy mask. A disabled mask is treated as absent
   during policy mask resolution. Access is controlled by the mask.

The auth token's access policy must allow `action:use/disablePolicyMask`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.last_rev_body import LastRevBody
from equinix.services.accessv1.models.policy_mask import PolicyMask
from equinix.services.accessv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://access.eqix.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.accessv1.Configuration(
    host = "https://access.eqix.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): bearerAuth
configuration = equinix.services.accessv1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.accessv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.accessv1.V1PolicyMaskApi(api_client)
    project_id = equinix.services.accessv1.ListGrantsProjectIdParameter() # ListGrantsProjectIdParameter | Globally unique identifier of a project. Callers may URL encode this value. Use `*` here to indicate that policyMaskId is an ERN.
    policy_mask_id = equinix.services.accessv1.DisablePolicyMaskPolicyMaskIdParameter() # DisablePolicyMaskPolicyMaskIdParameter | Uniquely identifies a policy mask globally or within a governing project. Callers may URL encode this value. When passing an ERN, callers *must* URL encode this value.
    last_rev_body = equinix.services.accessv1.LastRevBody() # LastRevBody | 

    try:
        # Disable Policy Mask
        api_response = api_instance.disable_policy_mask(project_id, policy_mask_id, last_rev_body)
        print("The response of V1PolicyMaskApi->disable_policy_mask:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1PolicyMaskApi->disable_policy_mask: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | [**ListGrantsProjectIdParameter**](.md)| Globally unique identifier of a project. Callers may URL encode this value. Use &#x60;*&#x60; here to indicate that policyMaskId is an ERN. | 
 **policy_mask_id** | [**DisablePolicyMaskPolicyMaskIdParameter**](.md)| Uniquely identifies a policy mask globally or within a governing project. Callers may URL encode this value. When passing an ERN, callers *must* URL encode this value. | 
 **last_rev_body** | [**LastRevBody**](LastRevBody.md)|  | 

### Return type

[**PolicyMask**](PolicyMask.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success |  -  |
**400** | Invalid input |  -  |
**500** | Internal server error |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **enable_policy_mask**
> PolicyMask enable_policy_mask(project_id, policy_mask_id, last_rev_body)

Enable Policy Mask

Allows a user to re-enable a disabled project-scoped policy mask.
   Access is controlled by the mask.

The auth token's access policy must allow `action:use/enablePolicyMask`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.last_rev_body import LastRevBody
from equinix.services.accessv1.models.policy_mask import PolicyMask
from equinix.services.accessv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://access.eqix.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.accessv1.Configuration(
    host = "https://access.eqix.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): bearerAuth
configuration = equinix.services.accessv1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.accessv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.accessv1.V1PolicyMaskApi(api_client)
    project_id = equinix.services.accessv1.ListGrantsProjectIdParameter() # ListGrantsProjectIdParameter | Globally unique identifier of a project. Callers may URL encode this value. Use `*` here to indicate that policyMaskId is an ERN.
    policy_mask_id = equinix.services.accessv1.DisablePolicyMaskPolicyMaskIdParameter() # DisablePolicyMaskPolicyMaskIdParameter | Uniquely identifies a policy mask globally or within a governing project. Callers may URL encode this value. When passing an ERN, callers *must* URL encode this value.
    last_rev_body = equinix.services.accessv1.LastRevBody() # LastRevBody | 

    try:
        # Enable Policy Mask
        api_response = api_instance.enable_policy_mask(project_id, policy_mask_id, last_rev_body)
        print("The response of V1PolicyMaskApi->enable_policy_mask:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1PolicyMaskApi->enable_policy_mask: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | [**ListGrantsProjectIdParameter**](.md)| Globally unique identifier of a project. Callers may URL encode this value. Use &#x60;*&#x60; here to indicate that policyMaskId is an ERN. | 
 **policy_mask_id** | [**DisablePolicyMaskPolicyMaskIdParameter**](.md)| Uniquely identifies a policy mask globally or within a governing project. Callers may URL encode this value. When passing an ERN, callers *must* URL encode this value. | 
 **last_rev_body** | [**LastRevBody**](LastRevBody.md)|  | 

### Return type

[**PolicyMask**](PolicyMask.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success |  -  |
**400** | Invalid input |  -  |
**500** | Internal server error |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_policy_mask**
> PolicyMask get_policy_mask(project_id, policy_mask_id)

Get Policy Mask

Allows a user to retrieve a project-scoped policy mask. Access is controlled by the mask.

The auth token's access policy must allow `action:use/getPolicyMask`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.policy_mask import PolicyMask
from equinix.services.accessv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://access.eqix.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.accessv1.Configuration(
    host = "https://access.eqix.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): bearerAuth
configuration = equinix.services.accessv1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.accessv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.accessv1.V1PolicyMaskApi(api_client)
    project_id = equinix.services.accessv1.ListGrantsProjectIdParameter() # ListGrantsProjectIdParameter | Globally unique identifier of a project. Callers may URL encode this value. Use `*` here to indicate that policyMaskId is an ERN.
    policy_mask_id = equinix.services.accessv1.DisablePolicyMaskPolicyMaskIdParameter() # DisablePolicyMaskPolicyMaskIdParameter | Uniquely identifies a policy mask globally or within a governing project. Callers may URL encode this value. When passing an ERN, callers *must* URL encode this value.

    try:
        # Get Policy Mask
        api_response = api_instance.get_policy_mask(project_id, policy_mask_id)
        print("The response of V1PolicyMaskApi->get_policy_mask:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1PolicyMaskApi->get_policy_mask: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | [**ListGrantsProjectIdParameter**](.md)| Globally unique identifier of a project. Callers may URL encode this value. Use &#x60;*&#x60; here to indicate that policyMaskId is an ERN. | 
 **policy_mask_id** | [**DisablePolicyMaskPolicyMaskIdParameter**](.md)| Uniquely identifies a policy mask globally or within a governing project. Callers may URL encode this value. When passing an ERN, callers *must* URL encode this value. | 

### Return type

[**PolicyMask**](PolicyMask.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success |  -  |
**400** | Invalid input |  -  |
**500** | Internal server error |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_policy_masks**
> PolicyMaskList list_policy_masks(project_id, page_token=page_token, page_size=page_size)

List Policy Masks

Allows a user to list project-scoped policy masks with pagination.
   Authorization is checked against the project.

The auth token's access policy must allow `action:use/listPolicyMasks`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.policy_mask_list import PolicyMaskList
from equinix.services.accessv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://access.eqix.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.accessv1.Configuration(
    host = "https://access.eqix.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): bearerAuth
configuration = equinix.services.accessv1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.accessv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.accessv1.V1PolicyMaskApi(api_client)
    project_id = 'project_id_example' # str | Globally unique identifier of a project. Callers may URL encode this value.
    page_token = 'page_token_example' # str | Opaque token identifying the page of results to retrieve. (optional)
    page_size = 56 # int | Maximum number of results to return per page. (optional)

    try:
        # List Policy Masks
        api_response = api_instance.list_policy_masks(project_id, page_token=page_token, page_size=page_size)
        print("The response of V1PolicyMaskApi->list_policy_masks:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1PolicyMaskApi->list_policy_masks: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **str**| Globally unique identifier of a project. Callers may URL encode this value. | 
 **page_token** | **str**| Opaque token identifying the page of results to retrieve. | [optional] 
 **page_size** | [**int**](.md)| Maximum number of results to return per page. | [optional] 

### Return type

[**PolicyMaskList**](PolicyMaskList.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success |  -  |
**400** | Invalid input |  -  |
**500** | Internal server error |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_policy_mask**
> PolicyMask update_policy_mask(project_id, policy_mask_id, update_policy_mask_body)

Update Policy Mask

Allows a user to update a project-scoped policy mask. Access is controlled by the mask.

The auth token's access policy must allow `action:use/updatePolicyMask`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.policy_mask import PolicyMask
from equinix.services.accessv1.models.update_policy_mask_body import UpdatePolicyMaskBody
from equinix.services.accessv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://access.eqix.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.accessv1.Configuration(
    host = "https://access.eqix.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): bearerAuth
configuration = equinix.services.accessv1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.accessv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.accessv1.V1PolicyMaskApi(api_client)
    project_id = equinix.services.accessv1.ListGrantsProjectIdParameter() # ListGrantsProjectIdParameter | Globally unique identifier of a project. Callers may URL encode this value. Use `*` here to indicate that policyMaskId is an ERN.
    policy_mask_id = equinix.services.accessv1.DisablePolicyMaskPolicyMaskIdParameter() # DisablePolicyMaskPolicyMaskIdParameter | Uniquely identifies a policy mask globally or within a governing project. Callers may URL encode this value. When passing an ERN, callers *must* URL encode this value.
    update_policy_mask_body = equinix.services.accessv1.UpdatePolicyMaskBody() # UpdatePolicyMaskBody | 

    try:
        # Update Policy Mask
        api_response = api_instance.update_policy_mask(project_id, policy_mask_id, update_policy_mask_body)
        print("The response of V1PolicyMaskApi->update_policy_mask:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1PolicyMaskApi->update_policy_mask: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | [**ListGrantsProjectIdParameter**](.md)| Globally unique identifier of a project. Callers may URL encode this value. Use &#x60;*&#x60; here to indicate that policyMaskId is an ERN. | 
 **policy_mask_id** | [**DisablePolicyMaskPolicyMaskIdParameter**](.md)| Uniquely identifies a policy mask globally or within a governing project. Callers may URL encode this value. When passing an ERN, callers *must* URL encode this value. | 
 **update_policy_mask_body** | [**UpdatePolicyMaskBody**](UpdatePolicyMaskBody.md)|  | 

### Return type

[**PolicyMask**](PolicyMask.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success |  -  |
**400** | Invalid input |  -  |
**500** | Internal server error |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

