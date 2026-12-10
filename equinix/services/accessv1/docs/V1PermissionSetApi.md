# equinix.services.accessv1.V1PermissionSetApi

All URIs are relative to *https://access.eqix.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_permission_set**](V1PermissionSetApi.md#create_permission_set) | **POST** /v1/projects/{projectId}/permissionSets | Create Permission Set
[**delete_permission_set**](V1PermissionSetApi.md#delete_permission_set) | **DELETE** /v1/projects/{projectId}/permissionSets/{permissionSetId} | Delete Permission Set
[**get_permission_set**](V1PermissionSetApi.md#get_permission_set) | **GET** /v1/projects/{projectId}/permissionSets/{permissionSetId} | Get Permission Set
[**list_permission_sets**](V1PermissionSetApi.md#list_permission_sets) | **GET** /v1/projects/{projectId}/permissionSets | List Permission Sets
[**update_permission_set**](V1PermissionSetApi.md#update_permission_set) | **PATCH** /v1/projects/{projectId}/permissionSets/{permissionSetId} | Update Permission Set


# **create_permission_set**
> PermissionSet create_permission_set(project_id, create_permission_set_body)

Create Permission Set

Allows users to define a permission set object which can then be used as a reusable building block when defining
   access policies.  The permission set is created in the project identified by the `projectId`. A
   permission set is conceptually a set of action/resource tuples. The set is computed based on the `permissions`,
   `intersect`, and `subtract` fields. Each of those fields is a unioned composite and are then combined by taking the
   `permissions` tuples, intersected with the `intersect` tuples, and then from that the `subtract` tuples are
   removed. Access to this operation is controlled by the project being accessed.

The auth token's access policy must allow `action:use/createPermissionSet`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.create_permission_set_body import CreatePermissionSetBody
from equinix.services.accessv1.models.permission_set import PermissionSet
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
    api_instance = equinix.services.accessv1.V1PermissionSetApi(api_client)
    project_id = 'project_id_example' # str | Globally unique identifier of a project. Callers may URL encode this value.
    create_permission_set_body = equinix.services.accessv1.CreatePermissionSetBody() # CreatePermissionSetBody | 

    try:
        # Create Permission Set
        api_response = api_instance.create_permission_set(project_id, create_permission_set_body)
        print("The response of V1PermissionSetApi->create_permission_set:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1PermissionSetApi->create_permission_set: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **str**| Globally unique identifier of a project. Callers may URL encode this value. | 
 **create_permission_set_body** | [**CreatePermissionSetBody**](CreatePermissionSetBody.md)|  | 

### Return type

[**PermissionSet**](PermissionSet.md)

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

# **delete_permission_set**
> delete_permission_set(project_id, permission_set_id, last_rev_body)

Delete Permission Set

Allows a user to delete a permission set identified by either the `permissionSetId` or the `permissionSetErn`
   parameter. The permission set must not be referenced by any other permission sets or access policies in order
   for it to be deleted. Access to this operation is controlled by the permission set being accessed.

The auth token's access policy must allow `action:use/deletePermissionSet`.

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
    api_instance = equinix.services.accessv1.V1PermissionSetApi(api_client)
    project_id = equinix.services.accessv1.ListGrantsProjectIdParameter() # ListGrantsProjectIdParameter | Globally unique identifier of a project. Callers may URL encode this value. Use `*` here to indicate that permissionSetId is an ERN.
    permission_set_id = equinix.services.accessv1.DeletePermissionSetPermissionSetIdParameter() # DeletePermissionSetPermissionSetIdParameter | Uniquely identifies a PermissionSet within a project. Callers may URL encode this value. When passing an ERN, callers *must* URL encode this value.
    last_rev_body = equinix.services.accessv1.LastRevBody() # LastRevBody | 

    try:
        # Delete Permission Set
        api_instance.delete_permission_set(project_id, permission_set_id, last_rev_body)
    except Exception as e:
        print("Exception when calling V1PermissionSetApi->delete_permission_set: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | [**ListGrantsProjectIdParameter**](.md)| Globally unique identifier of a project. Callers may URL encode this value. Use &#x60;*&#x60; here to indicate that permissionSetId is an ERN. | 
 **permission_set_id** | [**DeletePermissionSetPermissionSetIdParameter**](.md)| Uniquely identifies a PermissionSet within a project. Callers may URL encode this value. When passing an ERN, callers *must* URL encode this value. | 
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

# **get_permission_set**
> PermissionSet get_permission_set(project_id, permission_set_id)

Get Permission Set

Allows a user to retrieve the definition of a permission set identified by `permissionSetId`.
   The permission set is retrieved from the project identified by `projectId`.
   Access to this operation is controlled by the permission set being accessed.

The auth token's access policy must allow `action:use/getPermissionSet`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.permission_set import PermissionSet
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
    api_instance = equinix.services.accessv1.V1PermissionSetApi(api_client)
    project_id = equinix.services.accessv1.ListGrantsProjectIdParameter() # ListGrantsProjectIdParameter | Globally unique identifier of a project. Callers may URL encode this value. Use `*` here to indicate that permissionSetId is an ERN.
    permission_set_id = equinix.services.accessv1.GetPermissionSetPermissionSetIdParameter() # GetPermissionSetPermissionSetIdParameter |  Callers may URL encode this value. When passing an ERN, callers *must* URL encode this value.

    try:
        # Get Permission Set
        api_response = api_instance.get_permission_set(project_id, permission_set_id)
        print("The response of V1PermissionSetApi->get_permission_set:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1PermissionSetApi->get_permission_set: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | [**ListGrantsProjectIdParameter**](.md)| Globally unique identifier of a project. Callers may URL encode this value. Use &#x60;*&#x60; here to indicate that permissionSetId is an ERN. | 
 **permission_set_id** | [**GetPermissionSetPermissionSetIdParameter**](.md)|  Callers may URL encode this value. When passing an ERN, callers *must* URL encode this value. | 

### Return type

[**PermissionSet**](PermissionSet.md)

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

# **list_permission_sets**
> PermissionSetList list_permission_sets(project_id)

List Permission Sets

Allows a user to page through all of the permission sets within a project. The project is identifed by the
   `projectId`. Access to this operation is controlled by the project being accessed.

The auth token's access policy must allow `action:use/listPermissionSets`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.permission_set_list import PermissionSetList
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
    api_instance = equinix.services.accessv1.V1PermissionSetApi(api_client)
    project_id = 'project_id_example' # str | Globally unique identifier of a project. Callers may URL encode this value.

    try:
        # List Permission Sets
        api_response = api_instance.list_permission_sets(project_id)
        print("The response of V1PermissionSetApi->list_permission_sets:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1PermissionSetApi->list_permission_sets: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **str**| Globally unique identifier of a project. Callers may URL encode this value. | 

### Return type

[**PermissionSetList**](PermissionSetList.md)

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

# **update_permission_set**
> PermissionSet update_permission_set(project_id, permission_set_id, update_permission_set_body)

Update Permission Set

Allows a user to update the definition of a permission set identified by the `permissionSetId`.
   The permission set is updated in the project identified by `projectId`. It is possible that
   some of the objects referenced by the updated permission set no longer exist or are no longer accessible. Such cases
   will produce an error unless the `allowBadRefs` parameter is set to "existing". Setting this parameter allows users
   to update permission sets even if something unrelated to their update has changed since the permission set was
   created. Using this flag allows urgent permission set changes to be made without requiring the caller to address
   issues outside of their immediate concrent. Access to this operation is controlled by the permission set being
   accessed.

The auth token's access policy must allow `action:use/updatePermissionSet`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.permission_set import PermissionSet
from equinix.services.accessv1.models.update_permission_set_body import UpdatePermissionSetBody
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
    api_instance = equinix.services.accessv1.V1PermissionSetApi(api_client)
    project_id = equinix.services.accessv1.ListGrantsProjectIdParameter() # ListGrantsProjectIdParameter | Globally unique identifier of a project. Callers may URL encode this value. Use `*` here to indicate that permissionSetId is an ERN.
    permission_set_id = equinix.services.accessv1.DeletePermissionSetPermissionSetIdParameter() # DeletePermissionSetPermissionSetIdParameter | Uniquely identifies a PermissionSet within a project. Callers may URL encode this value. When passing an ERN, callers *must* URL encode this value.
    update_permission_set_body = equinix.services.accessv1.UpdatePermissionSetBody() # UpdatePermissionSetBody | 

    try:
        # Update Permission Set
        api_response = api_instance.update_permission_set(project_id, permission_set_id, update_permission_set_body)
        print("The response of V1PermissionSetApi->update_permission_set:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1PermissionSetApi->update_permission_set: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | [**ListGrantsProjectIdParameter**](.md)| Globally unique identifier of a project. Callers may URL encode this value. Use &#x60;*&#x60; here to indicate that permissionSetId is an ERN. | 
 **permission_set_id** | [**DeletePermissionSetPermissionSetIdParameter**](.md)| Uniquely identifies a PermissionSet within a project. Callers may URL encode this value. When passing an ERN, callers *must* URL encode this value. | 
 **update_permission_set_body** | [**UpdatePermissionSetBody**](UpdatePermissionSetBody.md)|  | 

### Return type

[**PermissionSet**](PermissionSet.md)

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

