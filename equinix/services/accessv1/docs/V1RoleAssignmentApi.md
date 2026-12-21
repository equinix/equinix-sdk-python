# equinix.services.accessv1.V1RoleAssignmentApi

All URIs are relative to *https://access.eqix.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_role_assignment**](V1RoleAssignmentApi.md#create_role_assignment) | **POST** /v1/roleAssignments | Create Role Assignment
[**delete_role_assignment**](V1RoleAssignmentApi.md#delete_role_assignment) | **DELETE** /v1/roleAssignments/{roleAssignmentId} | Delete Role Assignment
[**get_role_assignment**](V1RoleAssignmentApi.md#get_role_assignment) | **GET** /v1/roleAssignments/{roleAssignmentId} | Get Role Assignment
[**list_role_assignments**](V1RoleAssignmentApi.md#list_role_assignments) | **GET** /v1/roleAssignments | List Role Assignments


# **create_role_assignment**
> RoleAssignment create_role_assignment(create_role_assignment_input)

Create Role Assignment

Create a new RoleAssignment, thereby granting the principal the permissions defined by the given Role.

The auth token's access policy must allow `action:use/createRoleAssignment`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.create_role_assignment_input import CreateRoleAssignmentInput
from equinix.services.accessv1.models.role_assignment import RoleAssignment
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
    api_instance = equinix.services.accessv1.V1RoleAssignmentApi(api_client)
    create_role_assignment_input = equinix.services.accessv1.CreateRoleAssignmentInput() # CreateRoleAssignmentInput | 

    try:
        # Create Role Assignment
        api_response = api_instance.create_role_assignment(create_role_assignment_input)
        print("The response of V1RoleAssignmentApi->create_role_assignment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1RoleAssignmentApi->create_role_assignment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_role_assignment_input** | [**CreateRoleAssignmentInput**](CreateRoleAssignmentInput.md)|  | 

### Return type

[**RoleAssignment**](RoleAssignment.md)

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

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_role_assignment**
> delete_role_assignment(role_assignment_id)

Delete Role Assignment

Delete an existing RoleAssignment, thereby removing the permissions granted to the principal by the given Role.

The auth token's access policy must allow `action:use/deleteRoleAssignment`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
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
    api_instance = equinix.services.accessv1.V1RoleAssignmentApi(api_client)
    role_assignment_id = 'role_assignment_id_example' # str | Uniquely identifies an access policy within a project. Callers may URL encode this value.

    try:
        # Delete Role Assignment
        api_instance.delete_role_assignment(role_assignment_id)
    except Exception as e:
        print("Exception when calling V1RoleAssignmentApi->delete_role_assignment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **role_assignment_id** | **str**| Uniquely identifies an access policy within a project. Callers may URL encode this value. | 

### Return type

void (empty response body)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Success |  -  |
**400** | Invalid input |  -  |
**500** | Internal server error |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_role_assignment**
> RoleAssignment get_role_assignment(role_assignment_id)

Get Role Assignment

Get a RoleAssignment by its id. For an Access Policy token, the
  RoleAssignment's assignmentScope must be at or below the project (if
  given, otherwise the project that owns the Access Policy) For a Role
  Assignment token, the RoleAssignment must be visible by the user and the
  project args are unsupported.

The auth token's access policy must allow `action:use/getRoleAssignment`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.role_assignment import RoleAssignment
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
    api_instance = equinix.services.accessv1.V1RoleAssignmentApi(api_client)
    role_assignment_id = 'role_assignment_id_example' # str | Uniquely identifies an access policy within a project. Callers may URL encode this value.

    try:
        # Get Role Assignment
        api_response = api_instance.get_role_assignment(role_assignment_id)
        print("The response of V1RoleAssignmentApi->get_role_assignment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1RoleAssignmentApi->get_role_assignment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **role_assignment_id** | **str**| Uniquely identifies an access policy within a project. Callers may URL encode this value. | 

### Return type

[**RoleAssignment**](RoleAssignment.md)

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

# **list_role_assignments**
> RoleAssignmentList list_role_assignments(assignment_scope_id, assignment_scope_type, page_token=page_token, page_size=page_size)

List Role Assignments

Get a page of all the RoleAssignments for the given assignment scope.

The auth token's access policy must allow `action:use/listRoleAssignments`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.role_assignment_list import RoleAssignmentList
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
    api_instance = equinix.services.accessv1.V1RoleAssignmentApi(api_client)
    assignment_scope_id = '07218c48-343d-43e2-9831-a2080445cd22' # str | Id of the object this assignment scope refers to
    assignment_scope_type = 'PROJECT' # str | Type of object that defines the scope of a role assignment (e.g. PROJECT, ORGANIZATION).
    page_token = 'page_token_example' # str | Opaque token identifying the page of results to retrieve. (optional)
    page_size = 56 # int | Maximum number of results to return per page. (optional)

    try:
        # List Role Assignments
        api_response = api_instance.list_role_assignments(assignment_scope_id, assignment_scope_type, page_token=page_token, page_size=page_size)
        print("The response of V1RoleAssignmentApi->list_role_assignments:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1RoleAssignmentApi->list_role_assignments: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **assignment_scope_id** | **str**| Id of the object this assignment scope refers to | 
 **assignment_scope_type** | **str**| Type of object that defines the scope of a role assignment (e.g. PROJECT, ORGANIZATION). | 
 **page_token** | **str**| Opaque token identifying the page of results to retrieve. | [optional] 
 **page_size** | [**int**](.md)| Maximum number of results to return per page. | [optional] 

### Return type

[**RoleAssignmentList**](RoleAssignmentList.md)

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

