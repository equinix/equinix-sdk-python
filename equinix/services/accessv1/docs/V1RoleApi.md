# equinix.services.accessv1.V1RoleApi

All URIs are relative to *https://access.eqix.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**list_roles**](V1RoleApi.md#list_roles) | **GET** /v1/roles | List Roles
[**list_roles_by_project_id**](V1RoleApi.md#list_roles_by_project_id) | **GET** /v1/projects/{projectId}/roles | list roles useable by project


# **list_roles**
> RoleList list_roles(page_token=page_token, page_size=page_size, project_id=project_id, project_ern=project_ern)

List Roles

Get a page of all the Roles visible. All System and Product roles are visibile,
  but visibility of Custom Roles depend on the claims in the token. For an
  Access Policy token, all Custom Roles usable by the project are visible (if
  given, otherwise the project that owns the Access Policy). For a Role
  Assignment token, all Custom Roles usable by the token's Organization are
  visible and the project args are unsupported.

The auth token's access policy must allow `action:use/listRoles`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.role_list import RoleList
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
    api_instance = equinix.services.accessv1.V1RoleApi(api_client)
    page_token = 'page_token_example' # str | Opaque token identifying the page of results to retrieve. (optional)
    page_size = 56 # int | Maximum number of results to return per page. (optional)
    project_id = 'project_id_example' # str | Globally unique identifier of a project. Mutually exclusive with projectErn. (optional)
    project_ern = 'project_ern_example' # str | Equinix Resource Name of a project. Mutually exclusive with projectId. (optional)

    try:
        # List Roles
        api_response = api_instance.list_roles(page_token=page_token, page_size=page_size, project_id=project_id, project_ern=project_ern)
        print("The response of V1RoleApi->list_roles:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1RoleApi->list_roles: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page_token** | **str**| Opaque token identifying the page of results to retrieve. | [optional] 
 **page_size** | [**int**](.md)| Maximum number of results to return per page. | [optional] 
 **project_id** | **str**| Globally unique identifier of a project. Mutually exclusive with projectErn. | [optional] 
 **project_ern** | **str**| Equinix Resource Name of a project. Mutually exclusive with projectId. | [optional] 

### Return type

[**RoleList**](RoleList.md)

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

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_roles_by_project_id**
> RoleList list_roles_by_project_id(project_id, page_token=page_token, page_size=page_size, project_ern=project_ern)

list roles useable by project

Get a page of all the Roles visible. All System and Product roles are visibile,
  but visibility of Custom Roles depend on the claims in the token. For an
  Access Policy token, all Custom Roles usable by the project are visible (if
  given, otherwise the project that owns the Access Policy). For a Role
  Assignment token, all Custom Roles usable by the token's Organization are
  visible and the project args are unsupported.

The auth token's access policy must allow `action:use/listRoles`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.role_list import RoleList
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
    api_instance = equinix.services.accessv1.V1RoleApi(api_client)
    project_id = 'project_id_example' # str | Globally unique identifier of a project. Callers may URL encode this value.
    page_token = 'page_token_example' # str | Opaque token identifying the page of results to retrieve. (optional)
    page_size = 56 # int | Maximum number of results to return per page. (optional)
    project_ern = 'project_ern_example' # str | Equinix Resource Name of a project. Mutually exclusive with projectId. (optional)

    try:
        # list roles useable by project
        api_response = api_instance.list_roles_by_project_id(project_id, page_token=page_token, page_size=page_size, project_ern=project_ern)
        print("The response of V1RoleApi->list_roles_by_project_id:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1RoleApi->list_roles_by_project_id: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **str**| Globally unique identifier of a project. Callers may URL encode this value. | 
 **page_token** | **str**| Opaque token identifying the page of results to retrieve. | [optional] 
 **page_size** | [**int**](.md)| Maximum number of results to return per page. | [optional] 
 **project_ern** | **str**| Equinix Resource Name of a project. Mutually exclusive with projectId. | [optional] 

### Return type

[**RoleList**](RoleList.md)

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

