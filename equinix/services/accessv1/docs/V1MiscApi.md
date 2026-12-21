# equinix.services.accessv1.V1MiscApi

All URIs are relative to *https://access.eqix.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_effective_permissions**](V1MiscApi.md#get_effective_permissions) | **GET** /v1/projects/{projectId}/effectivePermissions | Get Effective Permissions
[**get_service_policy_schema**](V1MiscApi.md#get_service_policy_schema) | **GET** /v1/projects/{projectId}/servicePolicySchemas | Get Service Policy Schema
[**list_action_sets**](V1MiscApi.md#list_action_sets) | **GET** /v1/projects/{projectId}/actionSets | List Action Sets
[**list_actions**](V1MiscApi.md#list_actions) | **GET** /v1/projects/{projectId}/actions | List Actions
[**list_resource_types**](V1MiscApi.md#list_resource_types) | **GET** /v1/projects/{projectId}/resourceTypes | List Resource Types
[**page_resource_type_actions**](V1MiscApi.md#page_resource_type_actions) | **GET** /v1/projects/{projectId}/resourceTypeActions | Page Resource Type Actions


# **get_effective_permissions**
> EffectivePermissions get_effective_permissions(project_id, service_id, project_ern=project_ern)

Get Effective Permissions

Returns a unified representation of the caller's permissions for a given service,
   based on the supplied access token.
   A user in possession of a valid access token is always authorized to perform this operation.
   There is no corresponding action id, because permission to perform the operation does not depend
   on the role assignments or access policy of the caller.

   Permissions are always returned in the context of a specific project.
   When a project id is not supplied, permissions are returned for the project containing access
   policy in the access token's scope. When the access token is not associated with an access policy,
   a project id must be specified.

The auth token's access policy must allow `action:use/getEffectivePermissions`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.effective_permissions import EffectivePermissions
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
    api_instance = equinix.services.accessv1.V1MiscApi(api_client)
    project_id = 'project_id_example' # str | Globally unique identifier of a project. Callers may URL encode this value.
    service_id = 'service_id_example' # str | Fully qualified, universally unique id of a service.
    project_ern = 'project_ern_example' # str | Equinix Resource Name of a project. Mutually exclusive with projectId. (optional)

    try:
        # Get Effective Permissions
        api_response = api_instance.get_effective_permissions(project_id, service_id, project_ern=project_ern)
        print("The response of V1MiscApi->get_effective_permissions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1MiscApi->get_effective_permissions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **str**| Globally unique identifier of a project. Callers may URL encode this value. | 
 **service_id** | **str**| Fully qualified, universally unique id of a service. | 
 **project_ern** | **str**| Equinix Resource Name of a project. Mutually exclusive with projectId. | [optional] 

### Return type

[**EffectivePermissions**](EffectivePermissions.md)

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

# **get_service_policy_schema**
> ServicePolicySchema get_service_policy_schema(project_id, service_id)

Get Service Policy Schema

Allows a user to retrieve the Cedar schema for the given service, in JSON representation. The Cedar schema describes
  the attributes and resource types that can be referenced in access policy conditions for each action of the
  service. Access is controlled based on the project identified by `projectId`.

The auth token's access policy must allow `action:use/getServicePolicySchema`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.service_policy_schema import ServicePolicySchema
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
    api_instance = equinix.services.accessv1.V1MiscApi(api_client)
    project_id = 'project_id_example' # str | Globally unique identifier of a project. Callers may URL encode this value.
    service_id = 'service_id_example' # str | Fully qualified, universally unique id of a service.

    try:
        # Get Service Policy Schema
        api_response = api_instance.get_service_policy_schema(project_id, service_id)
        print("The response of V1MiscApi->get_service_policy_schema:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1MiscApi->get_service_policy_schema: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **str**| Globally unique identifier of a project. Callers may URL encode this value. | 
 **service_id** | **str**| Fully qualified, universally unique id of a service. | 

### Return type

[**ServicePolicySchema**](ServicePolicySchema.md)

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

# **list_action_sets**
> ServiceActionSetNoErnList list_action_sets(project_id, service_id, page_token=page_token, page_size=page_size, project_ern=project_ern)

List Action Sets

Allows a user to page through the action sets defined for a given `serviceId`. This allows users to discover what
  action sets are available to be used when defining access policies. Access to this is operation is controlled by
  the project specified by `projectId`.  The results are filtered according to the service mask of that same project.

The auth token's access policy must allow `action:use/listActionSets`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.service_action_set_no_ern_list import ServiceActionSetNoErnList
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
    api_instance = equinix.services.accessv1.V1MiscApi(api_client)
    project_id = 'project_id_example' # str | Globally unique identifier of a project. Callers may URL encode this value.
    service_id = 'service_id_example' # str | Fully qualified, universally unique id of a service.
    page_token = 'page_token_example' # str | Opaque token identifying the page of results to retrieve. (optional)
    page_size = 56 # int | Maximum number of results to return per page. (optional)
    project_ern = 'project_ern_example' # str | Equinix Resource Name of a project. Mutually exclusive with projectId. (optional)

    try:
        # List Action Sets
        api_response = api_instance.list_action_sets(project_id, service_id, page_token=page_token, page_size=page_size, project_ern=project_ern)
        print("The response of V1MiscApi->list_action_sets:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1MiscApi->list_action_sets: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **str**| Globally unique identifier of a project. Callers may URL encode this value. | 
 **service_id** | **str**| Fully qualified, universally unique id of a service. | 
 **page_token** | **str**| Opaque token identifying the page of results to retrieve. | [optional] 
 **page_size** | [**int**](.md)| Maximum number of results to return per page. | [optional] 
 **project_ern** | **str**| Equinix Resource Name of a project. Mutually exclusive with projectId. | [optional] 

### Return type

[**ServiceActionSetNoErnList**](ServiceActionSetNoErnList.md)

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

# **list_actions**
> ActionList list_actions(project_id, service_id, page_token=page_token, page_size=page_size, project_ern=project_ern)

List Actions

Allows a user to page through the actions defined for a given `serviceId`. This allows users to discover what actions
  are available to be used when defining access policies.  Access to this is operation is controlled by
  the project specified by `projectId`.  The results are filtered
  according to the service mask of that same project. The results will include actions from all of the
  aspects which are accessible based on the service mask. When the service mask does not allow any access to the
  service an exception is thrown.

The auth token's access policy must allow `action:use/listActions`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.action_list import ActionList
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
    api_instance = equinix.services.accessv1.V1MiscApi(api_client)
    project_id = 'project_id_example' # str | Globally unique identifier of a project. Callers may URL encode this value.
    service_id = 'service_id_example' # str | Fully qualified, universally unique id of a service.
    page_token = 'page_token_example' # str | Opaque token identifying the page of results to retrieve. (optional)
    page_size = 56 # int | Maximum number of results to return per page. (optional)
    project_ern = 'project_ern_example' # str | Equinix Resource Name of a project. Mutually exclusive with projectId. (optional)

    try:
        # List Actions
        api_response = api_instance.list_actions(project_id, service_id, page_token=page_token, page_size=page_size, project_ern=project_ern)
        print("The response of V1MiscApi->list_actions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1MiscApi->list_actions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **str**| Globally unique identifier of a project. Callers may URL encode this value. | 
 **service_id** | **str**| Fully qualified, universally unique id of a service. | 
 **page_token** | **str**| Opaque token identifying the page of results to retrieve. | [optional] 
 **page_size** | [**int**](.md)| Maximum number of results to return per page. | [optional] 
 **project_ern** | **str**| Equinix Resource Name of a project. Mutually exclusive with projectId. | [optional] 

### Return type

[**ActionList**](ActionList.md)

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

# **list_resource_types**
> ResourceTypeList list_resource_types(project_id, service_id, page_token=page_token, page_size=page_size, project_ern=project_ern)

List Resource Types

Allows a user to page through the resource types defined for a given `serviceId`. This allows users to discover what
  resource types are available to be used when defining access policies. Access to this is operation is controlled by
  the project specified by `projectId`. When the service mask that
  applies to the project does not allow any access to the service an exception is thrown.

The auth token's access policy must allow `action:use/listResourceTypes`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.resource_type_list import ResourceTypeList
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
    api_instance = equinix.services.accessv1.V1MiscApi(api_client)
    project_id = 'project_id_example' # str | Globally unique identifier of a project. Callers may URL encode this value.
    service_id = 'service_id_example' # str | Fully qualified, universally unique id of a service.
    page_token = 'page_token_example' # str | Opaque token identifying the page of results to retrieve. (optional)
    page_size = 56 # int | Maximum number of results to return per page. (optional)
    project_ern = 'project_ern_example' # str | Equinix Resource Name of a project. Mutually exclusive with projectId. (optional)

    try:
        # List Resource Types
        api_response = api_instance.list_resource_types(project_id, service_id, page_token=page_token, page_size=page_size, project_ern=project_ern)
        print("The response of V1MiscApi->list_resource_types:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1MiscApi->list_resource_types: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **str**| Globally unique identifier of a project. Callers may URL encode this value. | 
 **service_id** | **str**| Fully qualified, universally unique id of a service. | 
 **page_token** | **str**| Opaque token identifying the page of results to retrieve. | [optional] 
 **page_size** | [**int**](.md)| Maximum number of results to return per page. | [optional] 
 **project_ern** | **str**| Equinix Resource Name of a project. Mutually exclusive with projectId. | [optional] 

### Return type

[**ResourceTypeList**](ResourceTypeList.md)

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

# **page_resource_type_actions**
> ResourceTypeActionPage page_resource_type_actions(project_id, service_id, resource_type, resource_type_service_id=resource_type_service_id, last_action=last_action, page_size=page_size, project_ern=project_ern)

Page Resource Type Actions

Allows a user to page through the actions which can be invoked for a given `serviceId` and `resourceType`. This
  allows users to discover what actions apply to what resource types when defining access policies.
  Access to this is operation is controlled by the project specified by `projectId`. When the service mask that
  applies to the project does not allow any access to the service an exception is thrown.

The auth token's access policy must allow `action:use/listResourceTypeActions`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.resource_type_action_page import ResourceTypeActionPage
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
    api_instance = equinix.services.accessv1.V1MiscApi(api_client)
    project_id = 'project_id_example' # str | Globally unique identifier of a project. Callers may URL encode this value.
    service_id = 'service_id_example' # str | Fully qualified, universally unique id of the service owning the resource type.
    resource_type = 'resource_type_example' # str | Identifies the resource type within the service.
    resource_type_service_id = 'resource_type_service_id_example' # str | Service id of the resource type, if different from serviceId. (optional)
    last_action = 'last_action_example' # str | Id of the last action received; used for cursor-based pagination. (optional)
    page_size = 56 # int | Maximum number of results to return per page. (optional)
    project_ern = 'project_ern_example' # str | Equinix Resource Name of a project. Mutually exclusive with projectId. (optional)

    try:
        # Page Resource Type Actions
        api_response = api_instance.page_resource_type_actions(project_id, service_id, resource_type, resource_type_service_id=resource_type_service_id, last_action=last_action, page_size=page_size, project_ern=project_ern)
        print("The response of V1MiscApi->page_resource_type_actions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1MiscApi->page_resource_type_actions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **str**| Globally unique identifier of a project. Callers may URL encode this value. | 
 **service_id** | **str**| Fully qualified, universally unique id of the service owning the resource type. | 
 **resource_type** | **str**| Identifies the resource type within the service. | 
 **resource_type_service_id** | **str**| Service id of the resource type, if different from serviceId. | [optional] 
 **last_action** | **str**| Id of the last action received; used for cursor-based pagination. | [optional] 
 **page_size** | [**int**](.md)| Maximum number of results to return per page. | [optional] 
 **project_ern** | **str**| Equinix Resource Name of a project. Mutually exclusive with projectId. | [optional] 

### Return type

[**ResourceTypeActionPage**](ResourceTypeActionPage.md)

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

