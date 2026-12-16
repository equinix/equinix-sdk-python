# equinix.services.accessv1.V1AccessPolicyApi

All URIs are relative to *https://access.eqix.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**add_grant**](V1AccessPolicyApi.md#add_grant) | **POST** /v1/projects/{projectId}/accessPolicies/{accessPolicyId}/grants | Add Grant
[**create_access_policy**](V1AccessPolicyApi.md#create_access_policy) | **POST** /v1/projects/{projectId}/accessPolicies | Create Access Policy
[**delete_access_policy**](V1AccessPolicyApi.md#delete_access_policy) | **DELETE** /v1/projects/{projectId}/accessPolicies/{accessPolicyId} | Delete Access Policy
[**disable_access_policy**](V1AccessPolicyApi.md#disable_access_policy) | **POST** /v1/projects/{projectId}/accessPolicies/{accessPolicyId}/disable | Disable Access Policy
[**enable_access_policy**](V1AccessPolicyApi.md#enable_access_policy) | **POST** /v1/projects/{projectId}/accessPolicies/{accessPolicyId}/enable | Enable Access Policy
[**get_access_policy**](V1AccessPolicyApi.md#get_access_policy) | **GET** /v1/projects/{projectId}/accessPolicies/{accessPolicyId} | Get Access Policy
[**list_access_policies**](V1AccessPolicyApi.md#list_access_policies) | **GET** /v1/projects/{projectId}/accessPolicies | List Access Policies
[**list_grants**](V1AccessPolicyApi.md#list_grants) | **GET** /v1/projects/{projectId}/accessPolicies/{accessPolicyId}/grants | List Grants
[**remove_grant**](V1AccessPolicyApi.md#remove_grant) | **DELETE** /v1/projects/{projectId}/accessPolicies/{accessPolicyId}/grants/{grantId} | Remove Grant
[**update_access_policy**](V1AccessPolicyApi.md#update_access_policy) | **PATCH** /v1/projects/{projectId}/accessPolicies/{accessPolicyId} | Update Access Policy


# **add_grant**
> AccessPolicyGrant add_grant(project_id, access_policy_id, add_grant_body)

Add Grant

Allows a user to add an external grant to an access policy including a managed policy. Access to this operation is
  controlled by the access policy being accessed.

The auth token's access policy must allow `action:use/addGrant`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.access_policy_grant import AccessPolicyGrant
from equinix.services.accessv1.models.add_grant_body import AddGrantBody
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
    api_instance = equinix.services.accessv1.V1AccessPolicyApi(api_client)
    project_id = equinix.services.accessv1.ListGrantsProjectIdParameter() # ListGrantsProjectIdParameter | Globally unique identifier of a project. Callers may URL encode this value. Use `*` here to indicate that accessPolicyId is an ERN.
    access_policy_id = equinix.services.accessv1.ListGrantsAccessPolicyIdParameter() # ListGrantsAccessPolicyIdParameter |  Callers may URL encode this value. When passing an ERN, callers *must* URL encode this value.
    add_grant_body = equinix.services.accessv1.AddGrantBody() # AddGrantBody | 

    try:
        # Add Grant
        api_response = api_instance.add_grant(project_id, access_policy_id, add_grant_body)
        print("The response of V1AccessPolicyApi->add_grant:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1AccessPolicyApi->add_grant: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | [**ListGrantsProjectIdParameter**](.md)| Globally unique identifier of a project. Callers may URL encode this value. Use &#x60;*&#x60; here to indicate that accessPolicyId is an ERN. | 
 **access_policy_id** | [**ListGrantsAccessPolicyIdParameter**](.md)|  Callers may URL encode this value. When passing an ERN, callers *must* URL encode this value. | 
 **add_grant_body** | [**AddGrantBody**](AddGrantBody.md)|  | 

### Return type

[**AccessPolicyGrant**](AccessPolicyGrant.md)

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

# **create_access_policy**
> AccessPolicy create_access_policy(project_id, create_access_policy_body)

Create Access Policy

Allows a user to create a new access policy. The access policy is created in the project identified by the
   `projectId`. An access policy contains that same data as a permission set but also includes the `grants`
   field for indicating what principals can use the access policy. Access to this operation is controlled by the project
   being accessed.

The auth token's access policy must allow `action:use/createAccessPolicy`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.access_policy import AccessPolicy
from equinix.services.accessv1.models.create_access_policy_body import CreateAccessPolicyBody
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
    api_instance = equinix.services.accessv1.V1AccessPolicyApi(api_client)
    project_id = 'project_id_example' # str | Globally unique identifier of a project. Callers may URL encode this value.
    create_access_policy_body = equinix.services.accessv1.CreateAccessPolicyBody() # CreateAccessPolicyBody | 

    try:
        # Create Access Policy
        api_response = api_instance.create_access_policy(project_id, create_access_policy_body)
        print("The response of V1AccessPolicyApi->create_access_policy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1AccessPolicyApi->create_access_policy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **str**| Globally unique identifier of a project. Callers may URL encode this value. | 
 **create_access_policy_body** | [**CreateAccessPolicyBody**](CreateAccessPolicyBody.md)|  | 

### Return type

[**AccessPolicy**](AccessPolicy.md)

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

# **delete_access_policy**
> delete_access_policy(project_id, access_policy_id, last_rev_body)

Delete Access Policy

Allows a user to delete an access policy identified by either the `accessPolicyId` or the `accessPolicyErn`
   parameter. The access policy is deleted from the project identified by the `accessPolicyErn` if provided, else in the
   project that owns the access policy being used to invoke the operation. The project must be disabled and not have any
   grants in order for it to be deleted. Access to this operation is controlled by the access policy being accessed.

The auth token's access policy must allow `action:use/deleteAccessPolicy`.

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
    api_instance = equinix.services.accessv1.V1AccessPolicyApi(api_client)
    project_id = equinix.services.accessv1.ListGrantsProjectIdParameter() # ListGrantsProjectIdParameter | Globally unique identifier of a project. Callers may URL encode this value. Use `*` here to indicate that accessPolicyId is an ERN.
    access_policy_id = equinix.services.accessv1.DeleteAccessPolicyAccessPolicyIdParameter() # DeleteAccessPolicyAccessPolicyIdParameter | Uniquely identifies an access policy within a project. Callers may URL encode this value. When passing an ERN, callers *must* URL encode this value.
    last_rev_body = equinix.services.accessv1.LastRevBody() # LastRevBody | 

    try:
        # Delete Access Policy
        api_instance.delete_access_policy(project_id, access_policy_id, last_rev_body)
    except Exception as e:
        print("Exception when calling V1AccessPolicyApi->delete_access_policy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | [**ListGrantsProjectIdParameter**](.md)| Globally unique identifier of a project. Callers may URL encode this value. Use &#x60;*&#x60; here to indicate that accessPolicyId is an ERN. | 
 **access_policy_id** | [**DeleteAccessPolicyAccessPolicyIdParameter**](.md)| Uniquely identifies an access policy within a project. Callers may URL encode this value. When passing an ERN, callers *must* URL encode this value. | 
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

# **disable_access_policy**
> AccessPolicy disable_access_policy(project_id, access_policy_id, last_rev_body)

Disable Access Policy

Allows a user to disable an access policy identified by either the `accessPolicyId` or the `accessPolicyErn`
   parameter. The access policy is updated in the project identified by the `accessPolicyErn` if provided, else in the
   project that owns the access policy being used to invoke the operation. Disabling an access policy means that it is
   not available for users to assume via token exchange and current tokens with this access policy as their scope will
   eventually lose access. Access to this operation is controlled by the access policy being accessed.

The auth token's access policy must allow `action:use/disableAccessPolicy`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.access_policy import AccessPolicy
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
    api_instance = equinix.services.accessv1.V1AccessPolicyApi(api_client)
    project_id = equinix.services.accessv1.ListGrantsProjectIdParameter() # ListGrantsProjectIdParameter | Globally unique identifier of a project. Callers may URL encode this value. Use `*` here to indicate that accessPolicyId is an ERN.
    access_policy_id = equinix.services.accessv1.DeleteAccessPolicyAccessPolicyIdParameter() # DeleteAccessPolicyAccessPolicyIdParameter | Uniquely identifies an access policy within a project. Callers may URL encode this value. When passing an ERN, callers *must* URL encode this value.
    last_rev_body = equinix.services.accessv1.LastRevBody() # LastRevBody | 

    try:
        # Disable Access Policy
        api_response = api_instance.disable_access_policy(project_id, access_policy_id, last_rev_body)
        print("The response of V1AccessPolicyApi->disable_access_policy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1AccessPolicyApi->disable_access_policy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | [**ListGrantsProjectIdParameter**](.md)| Globally unique identifier of a project. Callers may URL encode this value. Use &#x60;*&#x60; here to indicate that accessPolicyId is an ERN. | 
 **access_policy_id** | [**DeleteAccessPolicyAccessPolicyIdParameter**](.md)| Uniquely identifies an access policy within a project. Callers may URL encode this value. When passing an ERN, callers *must* URL encode this value. | 
 **last_rev_body** | [**LastRevBody**](LastRevBody.md)|  | 

### Return type

[**AccessPolicy**](AccessPolicy.md)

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

# **enable_access_policy**
> AccessPolicy enable_access_policy(project_id, access_policy_id, last_rev_body)

Enable Access Policy

Allows a user to enable an access policy identified by either the `accessPolicyId` or the `accessPolicyErn`
   parameter. The access policy is updated in the project identified by the `accessPolicyErn` if provided, else in the
   project that owns the access policy being used to invoke the operation. This reverses the effect of disabling an
   access policy. Access to this operation is controlled by the access policy being accessed.

The auth token's access policy must allow `action:use/enableAccessPolicy`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.access_policy import AccessPolicy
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
    api_instance = equinix.services.accessv1.V1AccessPolicyApi(api_client)
    project_id = equinix.services.accessv1.ListGrantsProjectIdParameter() # ListGrantsProjectIdParameter | Globally unique identifier of a project. Callers may URL encode this value. Use `*` here to indicate that accessPolicyId is an ERN.
    access_policy_id = equinix.services.accessv1.DeleteAccessPolicyAccessPolicyIdParameter() # DeleteAccessPolicyAccessPolicyIdParameter | Uniquely identifies an access policy within a project. Callers may URL encode this value. When passing an ERN, callers *must* URL encode this value.
    last_rev_body = equinix.services.accessv1.LastRevBody() # LastRevBody | 

    try:
        # Enable Access Policy
        api_response = api_instance.enable_access_policy(project_id, access_policy_id, last_rev_body)
        print("The response of V1AccessPolicyApi->enable_access_policy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1AccessPolicyApi->enable_access_policy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | [**ListGrantsProjectIdParameter**](.md)| Globally unique identifier of a project. Callers may URL encode this value. Use &#x60;*&#x60; here to indicate that accessPolicyId is an ERN. | 
 **access_policy_id** | [**DeleteAccessPolicyAccessPolicyIdParameter**](.md)| Uniquely identifies an access policy within a project. Callers may URL encode this value. When passing an ERN, callers *must* URL encode this value. | 
 **last_rev_body** | [**LastRevBody**](LastRevBody.md)|  | 

### Return type

[**AccessPolicy**](AccessPolicy.md)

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

# **get_access_policy**
> AccessPolicy get_access_policy(project_id, access_policy_id)

Get Access Policy

Allows a user to retrieve the definition of an access policy identified by `accessPolicyId`.
   The access policy is retrieved from the project identified by `projectId`.
   Access to this operation is controlled by the access policy being accessed.

The auth token's access policy must allow `action:use/getAccessPolicy`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.access_policy import AccessPolicy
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
    api_instance = equinix.services.accessv1.V1AccessPolicyApi(api_client)
    project_id = equinix.services.accessv1.ListGrantsProjectIdParameter() # ListGrantsProjectIdParameter | Globally unique identifier of a project. Callers may URL encode this value. Use `*` here to indicate that accessPolicyId is an ERN.
    access_policy_id = equinix.services.accessv1.ListGrantsAccessPolicyIdParameter() # ListGrantsAccessPolicyIdParameter |  Callers may URL encode this value. When passing an ERN, callers *must* URL encode this value.

    try:
        # Get Access Policy
        api_response = api_instance.get_access_policy(project_id, access_policy_id)
        print("The response of V1AccessPolicyApi->get_access_policy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1AccessPolicyApi->get_access_policy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | [**ListGrantsProjectIdParameter**](.md)| Globally unique identifier of a project. Callers may URL encode this value. Use &#x60;*&#x60; here to indicate that accessPolicyId is an ERN. | 
 **access_policy_id** | [**ListGrantsAccessPolicyIdParameter**](.md)|  Callers may URL encode this value. When passing an ERN, callers *must* URL encode this value. | 

### Return type

[**AccessPolicy**](AccessPolicy.md)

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

# **list_access_policies**
> AccessPolicyList list_access_policies(project_id)

List Access Policies

Allows a user to page through all of the access policies within a project. The project is identified by
   `projectId`. Access to this operation is controlled by the project being accessed.

The auth token's access policy must allow `action:use/listAccessPolicies`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.access_policy_list import AccessPolicyList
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
    api_instance = equinix.services.accessv1.V1AccessPolicyApi(api_client)
    project_id = 'project_id_example' # str | Globally unique identifier of a project. Callers may URL encode this value.

    try:
        # List Access Policies
        api_response = api_instance.list_access_policies(project_id)
        print("The response of V1AccessPolicyApi->list_access_policies:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1AccessPolicyApi->list_access_policies: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **str**| Globally unique identifier of a project. Callers may URL encode this value. | 

### Return type

[**AccessPolicyList**](AccessPolicyList.md)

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

# **list_grants**
> AccessPolicyGrantList list_grants(project_id, access_policy_id, page_token=page_token, page_size=page_size)

List Grants

Allows a user to page through the external grants of an access policy including a managed policy. Access to this
  operation is controlled by the access policy being accessed.

The auth token's access policy must allow `action:use/listGrants`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.access_policy_grant_list import AccessPolicyGrantList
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
    api_instance = equinix.services.accessv1.V1AccessPolicyApi(api_client)
    project_id = equinix.services.accessv1.ListGrantsProjectIdParameter() # ListGrantsProjectIdParameter | Globally unique identifier of a project. Callers may URL encode this value. Use `*` here to indicate that accessPolicyId is an ERN.
    access_policy_id = equinix.services.accessv1.ListGrantsAccessPolicyIdParameter() # ListGrantsAccessPolicyIdParameter |  Callers may URL encode this value. When passing an ERN, callers *must* URL encode this value.
    page_token = 'page_token_example' # str | Opaque token identifying the page of results to retrieve. (optional)
    page_size = 56 # int | Maximum number of results to return per page. (optional)

    try:
        # List Grants
        api_response = api_instance.list_grants(project_id, access_policy_id, page_token=page_token, page_size=page_size)
        print("The response of V1AccessPolicyApi->list_grants:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1AccessPolicyApi->list_grants: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | [**ListGrantsProjectIdParameter**](.md)| Globally unique identifier of a project. Callers may URL encode this value. Use &#x60;*&#x60; here to indicate that accessPolicyId is an ERN. | 
 **access_policy_id** | [**ListGrantsAccessPolicyIdParameter**](.md)|  Callers may URL encode this value. When passing an ERN, callers *must* URL encode this value. | 
 **page_token** | **str**| Opaque token identifying the page of results to retrieve. | [optional] 
 **page_size** | [**int**](.md)| Maximum number of results to return per page. | [optional] 

### Return type

[**AccessPolicyGrantList**](AccessPolicyGrantList.md)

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

# **remove_grant**
> remove_grant(grant_id, project_id, access_policy_id)

Remove Grant

Allows a user to remove an external grant from an access policy including a managed policy. Access to this operation
  is controlled by the access policy being accessed.

The auth token's access policy must allow `action:use/removeGrant`.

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
    api_instance = equinix.services.accessv1.V1AccessPolicyApi(api_client)
    grant_id = 'grant_id_example' # str | Uniquely identifies an access policy grant. Callers may URL encode this value.
    project_id = equinix.services.accessv1.ListGrantsProjectIdParameter() # ListGrantsProjectIdParameter | Globally unique identifier of a project. Callers may URL encode this value. Use `*` here to indicate that accessPolicyId is an ERN.
    access_policy_id = equinix.services.accessv1.ListGrantsAccessPolicyIdParameter() # ListGrantsAccessPolicyIdParameter |  Callers may URL encode this value. When passing an ERN, callers *must* URL encode this value.

    try:
        # Remove Grant
        api_instance.remove_grant(grant_id, project_id, access_policy_id)
    except Exception as e:
        print("Exception when calling V1AccessPolicyApi->remove_grant: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **grant_id** | **str**| Uniquely identifies an access policy grant. Callers may URL encode this value. | 
 **project_id** | [**ListGrantsProjectIdParameter**](.md)| Globally unique identifier of a project. Callers may URL encode this value. Use &#x60;*&#x60; here to indicate that accessPolicyId is an ERN. | 
 **access_policy_id** | [**ListGrantsAccessPolicyIdParameter**](.md)|  Callers may URL encode this value. When passing an ERN, callers *must* URL encode this value. | 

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

# **update_access_policy**
> AccessPolicy update_access_policy(project_id, access_policy_id, update_access_policy_body)

Update Access Policy

Allows a user to update the definition of an access policy identified by the `accessPolicyId`.
   The access policy is updated in the project identified by the `projectId`. It is possible that
   some of the objects referenced by the updated access policy no longer exist or are no longer accessible. Such cases
   will produce an error unless the `allowBadRefs` parameter is set to "existing". Setting this parameter allows users
   to update access policies even if something unrelated to their update has changed since the access policy was
   created. Using this flag allows urgent access policy changes to be made without requiring the caller to address
   issues outside of their immediate concrent. Access to this operation is controlled by the access policy being
   accessed.

The auth token's access policy must allow `action:use/updateAccessPolicy`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.accessv1
from equinix.services.accessv1.models.access_policy import AccessPolicy
from equinix.services.accessv1.models.update_access_policy_body import UpdateAccessPolicyBody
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
    api_instance = equinix.services.accessv1.V1AccessPolicyApi(api_client)
    project_id = equinix.services.accessv1.ListGrantsProjectIdParameter() # ListGrantsProjectIdParameter | Globally unique identifier of a project. Callers may URL encode this value. Use `*` here to indicate that accessPolicyId is an ERN.
    access_policy_id = equinix.services.accessv1.DeleteAccessPolicyAccessPolicyIdParameter() # DeleteAccessPolicyAccessPolicyIdParameter | Uniquely identifies an access policy within a project. Callers may URL encode this value. When passing an ERN, callers *must* URL encode this value.
    update_access_policy_body = equinix.services.accessv1.UpdateAccessPolicyBody() # UpdateAccessPolicyBody | 

    try:
        # Update Access Policy
        api_response = api_instance.update_access_policy(project_id, access_policy_id, update_access_policy_body)
        print("The response of V1AccessPolicyApi->update_access_policy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1AccessPolicyApi->update_access_policy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | [**ListGrantsProjectIdParameter**](.md)| Globally unique identifier of a project. Callers may URL encode this value. Use &#x60;*&#x60; here to indicate that accessPolicyId is an ERN. | 
 **access_policy_id** | [**DeleteAccessPolicyAccessPolicyIdParameter**](.md)| Uniquely identifies an access policy within a project. Callers may URL encode this value. When passing an ERN, callers *must* URL encode this value. | 
 **update_access_policy_body** | [**UpdateAccessPolicyBody**](UpdateAccessPolicyBody.md)|  | 

### Return type

[**AccessPolicy**](AccessPolicy.md)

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

