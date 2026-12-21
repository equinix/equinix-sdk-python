# equinix.services.accessv1.V1PrincipalPolicyApi

All URIs are relative to *https://access.eqix.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**disable_principal_policy**](V1PrincipalPolicyApi.md#disable_principal_policy) | **POST** /v1/projects/{projectId}/principalPolicies/{userPrincipal}/disable | Disable Principal Policy
[**enable_principal_policy**](V1PrincipalPolicyApi.md#enable_principal_policy) | **POST** /v1/projects/{projectId}/principalPolicies/{userPrincipal}/enable | Enable Principal Policy
[**get_principal_policy**](V1PrincipalPolicyApi.md#get_principal_policy) | **GET** /v1/projects/{projectId}/principalPolicies/{userPrincipal} | Get Principal Policy
[**list_principal_policies**](V1PrincipalPolicyApi.md#list_principal_policies) | **GET** /v1/projects/{projectId}/principalPolicies | List Principal Policies
[**update_principal_policy**](V1PrincipalPolicyApi.md#update_principal_policy) | **PATCH** /v1/projects/{projectId}/principalPolicies/{userPrincipal} | Update Principal Policy


# **disable_principal_policy**
> PrincipalPolicy disable_principal_policy(project_id, user_principal, last_rev_body)

Disable Principal Policy

Disables a principal policy in a project by user principal. Disabling a principal policy means
   it will not be available for use by the principal and will appear as if it does not exist via
   access-use APIs. Access to this operation is controlled at the project level.

The auth token's access policy must allow `action:use/disablePrincipalPolicy`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.last_rev_body import LastRevBody
from equinix.services.accessv1.models.principal_policy import PrincipalPolicy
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
    api_instance = equinix.services.accessv1.V1PrincipalPolicyApi(api_client)
    project_id = 'project_id_example' # str | Globally unique identifier of a project. Callers may URL encode this value.
    user_principal = 'user_principal_example' # str | Globally unique string identifier for a principal formatted like \"principal:...\". Callers may URL encode this value.
    last_rev_body = equinix.services.accessv1.LastRevBody() # LastRevBody | 

    try:
        # Disable Principal Policy
        api_response = api_instance.disable_principal_policy(project_id, user_principal, last_rev_body)
        print("The response of V1PrincipalPolicyApi->disable_principal_policy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1PrincipalPolicyApi->disable_principal_policy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **str**| Globally unique identifier of a project. Callers may URL encode this value. | 
 **user_principal** | **str**| Globally unique string identifier for a principal formatted like \&quot;principal:...\&quot;. Callers may URL encode this value. | 
 **last_rev_body** | [**LastRevBody**](LastRevBody.md)|  | 

### Return type

[**PrincipalPolicy**](PrincipalPolicy.md)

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

# **enable_principal_policy**
> PrincipalPolicy enable_principal_policy(project_id, user_principal, last_rev_body)

Enable Principal Policy

Enables a principal policy in a project by user principal. This reverses the effect of
   disabling a principal policy. Access to this operation is controlled at the project level.

The auth token's access policy must allow `action:use/enablePrincipalPolicy`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.last_rev_body import LastRevBody
from equinix.services.accessv1.models.principal_policy import PrincipalPolicy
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
    api_instance = equinix.services.accessv1.V1PrincipalPolicyApi(api_client)
    project_id = 'project_id_example' # str | Globally unique identifier of a project. Callers may URL encode this value.
    user_principal = 'user_principal_example' # str | Globally unique string identifier for a principal formatted like \"principal:...\". Callers may URL encode this value.
    last_rev_body = equinix.services.accessv1.LastRevBody() # LastRevBody | 

    try:
        # Enable Principal Policy
        api_response = api_instance.enable_principal_policy(project_id, user_principal, last_rev_body)
        print("The response of V1PrincipalPolicyApi->enable_principal_policy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1PrincipalPolicyApi->enable_principal_policy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **str**| Globally unique identifier of a project. Callers may URL encode this value. | 
 **user_principal** | **str**| Globally unique string identifier for a principal formatted like \&quot;principal:...\&quot;. Callers may URL encode this value. | 
 **last_rev_body** | [**LastRevBody**](LastRevBody.md)|  | 

### Return type

[**PrincipalPolicy**](PrincipalPolicy.md)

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

# **get_principal_policy**
> PrincipalPolicy get_principal_policy(project_id, user_principal)

Get Principal Policy

Retrieves a principal policy in a project by user principal. Access to this operation
   is controlled at the project level. Returns nil if the policy is disabled.

The auth token's access policy must allow `action:use/getPrincipalPolicy`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.principal_policy import PrincipalPolicy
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
    api_instance = equinix.services.accessv1.V1PrincipalPolicyApi(api_client)
    project_id = 'project_id_example' # str | Globally unique identifier of a project. Callers may URL encode this value.
    user_principal = 'user_principal_example' # str | Globally unique string identifier for a principal formatted like \"principal:...\". Callers may URL encode this value.

    try:
        # Get Principal Policy
        api_response = api_instance.get_principal_policy(project_id, user_principal)
        print("The response of V1PrincipalPolicyApi->get_principal_policy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1PrincipalPolicyApi->get_principal_policy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **str**| Globally unique identifier of a project. Callers may URL encode this value. | 
 **user_principal** | **str**| Globally unique string identifier for a principal formatted like \&quot;principal:...\&quot;. Callers may URL encode this value. | 

### Return type

[**PrincipalPolicy**](PrincipalPolicy.md)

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

# **list_principal_policies**
> PrincipalPolicyList list_principal_policies(project_id, page_token=page_token, page_size=page_size)

List Principal Policies

Allows an admin to list principal policies in a project with pagination. Access to this
   operation is controlled by the project. Includes disabled policies so admins can re-enable them.

The auth token's access policy must allow `action:use/listPrincipalPolicies`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.principal_policy_list import PrincipalPolicyList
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
    api_instance = equinix.services.accessv1.V1PrincipalPolicyApi(api_client)
    project_id = 'project_id_example' # str | Globally unique identifier of a project. Callers may URL encode this value.
    page_token = 'page_token_example' # str | Opaque token identifying the page of results to retrieve. (optional)
    page_size = 56 # int | Maximum number of results to return per page. (optional)

    try:
        # List Principal Policies
        api_response = api_instance.list_principal_policies(project_id, page_token=page_token, page_size=page_size)
        print("The response of V1PrincipalPolicyApi->list_principal_policies:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1PrincipalPolicyApi->list_principal_policies: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **str**| Globally unique identifier of a project. Callers may URL encode this value. | 
 **page_token** | **str**| Opaque token identifying the page of results to retrieve. | [optional] 
 **page_size** | [**int**](.md)| Maximum number of results to return per page. | [optional] 

### Return type

[**PrincipalPolicyList**](PrincipalPolicyList.md)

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

# **update_principal_policy**
> PrincipalPolicy update_principal_policy(project_id, user_principal, update_principal_policy_body)

Update Principal Policy

Updates a principal policy in a project by user principal. Access to this operation
   is controlled at the project level. Fails if the policy is disabled.

The auth token's access policy must allow `action:use/updatePrincipalPolicy`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.principal_policy import PrincipalPolicy
from equinix.services.accessv1.models.update_principal_policy_body import UpdatePrincipalPolicyBody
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
    api_instance = equinix.services.accessv1.V1PrincipalPolicyApi(api_client)
    project_id = 'project_id_example' # str | Globally unique identifier of a project. Callers may URL encode this value.
    user_principal = 'user_principal_example' # str | Globally unique string identifier for a principal formatted like \"principal:...\". Callers may URL encode this value.
    update_principal_policy_body = equinix.services.accessv1.UpdatePrincipalPolicyBody() # UpdatePrincipalPolicyBody | 

    try:
        # Update Principal Policy
        api_response = api_instance.update_principal_policy(project_id, user_principal, update_principal_policy_body)
        print("The response of V1PrincipalPolicyApi->update_principal_policy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1PrincipalPolicyApi->update_principal_policy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **str**| Globally unique identifier of a project. Callers may URL encode this value. | 
 **user_principal** | **str**| Globally unique string identifier for a principal formatted like \&quot;principal:...\&quot;. Callers may URL encode this value. | 
 **update_principal_policy_body** | [**UpdatePrincipalPolicyBody**](UpdatePrincipalPolicyBody.md)|  | 

### Return type

[**PrincipalPolicy**](PrincipalPolicy.md)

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

