# equinix.services.stsv1.V1OidcProviderApi

All URIs are relative to *https://sts.eqix.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_oidc_provider**](V1OidcProviderApi.md#create_oidc_provider) | **POST** /v1/projects/{projectId}/oidcProviders | Create OIDC Provider
[**delete_oidc_provider**](V1OidcProviderApi.md#delete_oidc_provider) | **DELETE** /v1/projects/{projectId}/oidcProviders/{idpId} | Delete OIDC Provider
[**page_oidc_providers**](V1OidcProviderApi.md#page_oidc_providers) | **GET** /v1/projects/{projectId}/oidcProviders | List OIDC Providers
[**patch_oidc_provider**](V1OidcProviderApi.md#patch_oidc_provider) | **PATCH** /v1/projects/{projectId}/oidcProviders/{idpId} | Patch OIDC Provider
[**resume_oidc_provider**](V1OidcProviderApi.md#resume_oidc_provider) | **POST** /v1/projects/{projectId}/oidcProviders/{idpId}/resume | Resume OIDC Provider
[**suspend_oidc_provider**](V1OidcProviderApi.md#suspend_oidc_provider) | **POST** /v1/projects/{projectId}/oidcProviders/{idpId}/suspend | Suspend OIDC Provider


# **create_oidc_provider**
> OIDCProvider create_oidc_provider(project_id, create_oidc_provider_body)

Create OIDC Provider

Allows a user to register a new OIDC provider for a root project. The OIDC provider is registered in the project
  which owns the access policy being used. The `idpPrefix` is used to create a unique `idpId` for this usage of the OIDC
  provider within the root project. The `idpPrefix` cannot be the same as any existing, suspended or non-suspended, OIDC
  provider records for this root project. This operation creates a trust relationship between the root project and the
  OIDC provider such that identity tokens from the OIDC provider will be accepted for token exchange. Access control is
  fine-grained, based on the project in which an OIDC provider is being created.

The auth token's access policy must allow `action:use/createOidcProvider`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.stsv1
from equinix.services.stsv1.models.create_oidc_provider_body import CreateOidcProviderBody
from equinix.services.stsv1.models.oidc_provider import OIDCProvider
from equinix.services.stsv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://sts.eqix.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.stsv1.Configuration(
    host = "https://sts.eqix.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): bearerAuth
configuration = equinix.services.stsv1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.stsv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.stsv1.V1OidcProviderApi(api_client)
    project_id = 'project_id_example' # str | Globally unique identifier of a project. Callers may URL encode this value.
    create_oidc_provider_body = equinix.services.stsv1.CreateOidcProviderBody() # CreateOidcProviderBody | 

    try:
        # Create OIDC Provider
        api_response = api_instance.create_oidc_provider(project_id, create_oidc_provider_body)
        print("The response of V1OidcProviderApi->create_oidc_provider:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1OidcProviderApi->create_oidc_provider: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **str**| Globally unique identifier of a project. Callers may URL encode this value. | 
 **create_oidc_provider_body** | [**CreateOidcProviderBody**](CreateOidcProviderBody.md)|  | 

### Return type

[**OIDCProvider**](OIDCProvider.md)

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

# **delete_oidc_provider**
> delete_oidc_provider(project_id, idp_id)

Delete OIDC Provider

Allows a user to permanently remove the trust relationship for an OIDC provider in a root project. This operation
  cannot be reversed. This operation causes the `idpId` of the OIDC provider to be permanently disabled for this root
  project. Even if `createOidcProvider` is used to register the same OIDC provider again it will be assigned a unique
  `idpId` within the root project. This operation applies for the project which owns the access policy being
  used. Access control is fine-grained based on the project which contains the OIDC provider.

The auth token's access policy must allow `action:use/deleteOidcProvider`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.stsv1
from equinix.services.stsv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://sts.eqix.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.stsv1.Configuration(
    host = "https://sts.eqix.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): bearerAuth
configuration = equinix.services.stsv1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.stsv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.stsv1.V1OidcProviderApi(api_client)
    project_id = 'project_id_example' # str | Globally unique identifier of a project. Callers may URL encode this value.
    idp_id = 'idp_id_example' # str | Uniquely identifies a trusted Identity Provider within a root project. Callers may URL encode this value.

    try:
        # Delete OIDC Provider
        api_instance.delete_oidc_provider(project_id, idp_id)
    except Exception as e:
        print("Exception when calling V1OidcProviderApi->delete_oidc_provider: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **str**| Globally unique identifier of a project. Callers may URL encode this value. | 
 **idp_id** | **str**| Uniquely identifies a trusted Identity Provider within a root project. Callers may URL encode this value. | 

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

# **page_oidc_providers**
> OIDCProviderPage page_oidc_providers(project_id, include_suspended=include_suspended, page_token=page_token, page_size=page_size)

List OIDC Providers

Allows a user to page through all of the OIDC providers which are defined for a root project.
  The project is identified by the project id or ern provided.
  Access control is fine-grained, based on the project whose OIDC providers are being listed.

The auth token's access policy must allow `action:use/pageOidcProviders`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.stsv1
from equinix.services.stsv1.models.oidc_provider_page import OIDCProviderPage
from equinix.services.stsv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://sts.eqix.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.stsv1.Configuration(
    host = "https://sts.eqix.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): bearerAuth
configuration = equinix.services.stsv1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.stsv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.stsv1.V1OidcProviderApi(api_client)
    project_id = 'project_id_example' # str | Globally unique identifier of a project. Callers may URL encode this value.
    include_suspended = false # bool | When true, include suspended OIDC providers in the results. (optional)
    page_token = 'page_token_example' # str | Opaque token identifying the page of results to retrieve. (optional)
    page_size = 56 # int | Maximum number of results to return per page. (optional)

    try:
        # List OIDC Providers
        api_response = api_instance.page_oidc_providers(project_id, include_suspended=include_suspended, page_token=page_token, page_size=page_size)
        print("The response of V1OidcProviderApi->page_oidc_providers:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1OidcProviderApi->page_oidc_providers: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **str**| Globally unique identifier of a project. Callers may URL encode this value. | 
 **include_suspended** | **bool**| When true, include suspended OIDC providers in the results. | [optional] 
 **page_token** | **str**| Opaque token identifying the page of results to retrieve. | [optional] 
 **page_size** | [**int**](.md)| Maximum number of results to return per page. | [optional] 

### Return type

[**OIDCProviderPage**](OIDCProviderPage.md)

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

# **patch_oidc_provider**
> OIDCProvider patch_oidc_provider(project_id, idp_id, patch_oidc_provider_body)

Patch OIDC Provider

Modify specific property values of an OIDCProvider, leaving the rest with their current values.
  Optional properties (e.g. groupMembershipClaims) may be unset by assigning them the value `{"$unset": true}`. Access
  control is fine-grained, based on the project containing the OIDC provider being updated.

The auth token's access policy must allow `action:use/patchOidcProvider`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.stsv1
from equinix.services.stsv1.models.oidc_provider import OIDCProvider
from equinix.services.stsv1.models.patch_oidc_provider_body import PatchOidcProviderBody
from equinix.services.stsv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://sts.eqix.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.stsv1.Configuration(
    host = "https://sts.eqix.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): bearerAuth
configuration = equinix.services.stsv1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.stsv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.stsv1.V1OidcProviderApi(api_client)
    project_id = 'project_id_example' # str | Globally unique identifier of a project. Callers may URL encode this value.
    idp_id = 'idp_id_example' # str | Uniquely identifies a trusted Identity Provider within a root project. Callers may URL encode this value.
    patch_oidc_provider_body = equinix.services.stsv1.PatchOidcProviderBody() # PatchOidcProviderBody | 

    try:
        # Patch OIDC Provider
        api_response = api_instance.patch_oidc_provider(project_id, idp_id, patch_oidc_provider_body)
        print("The response of V1OidcProviderApi->patch_oidc_provider:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1OidcProviderApi->patch_oidc_provider: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **str**| Globally unique identifier of a project. Callers may URL encode this value. | 
 **idp_id** | **str**| Uniquely identifies a trusted Identity Provider within a root project. Callers may URL encode this value. | 
 **patch_oidc_provider_body** | [**PatchOidcProviderBody**](PatchOidcProviderBody.md)|  | 

### Return type

[**OIDCProvider**](OIDCProvider.md)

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

# **resume_oidc_provider**
> resume_oidc_provider(project_id, idp_id)

Resume OIDC Provider

Allows a user to restore the trust relationship for an OIDC provider in a root project. This operation applies for
  the project which owns the access policy being used. Access control is fine-grained based on the project which
  contains the OIDC provider.

The auth token's access policy must allow `action:use/resumeOidcProvider`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.stsv1
from equinix.services.stsv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://sts.eqix.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.stsv1.Configuration(
    host = "https://sts.eqix.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): bearerAuth
configuration = equinix.services.stsv1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.stsv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.stsv1.V1OidcProviderApi(api_client)
    project_id = 'project_id_example' # str | Globally unique identifier of a project. Callers may URL encode this value.
    idp_id = 'idp_id_example' # str | Uniquely identifies a trusted Identity Provider within a root project. Callers may URL encode this value.

    try:
        # Resume OIDC Provider
        api_instance.resume_oidc_provider(project_id, idp_id)
    except Exception as e:
        print("Exception when calling V1OidcProviderApi->resume_oidc_provider: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **str**| Globally unique identifier of a project. Callers may URL encode this value. | 
 **idp_id** | **str**| Uniquely identifies a trusted Identity Provider within a root project. Callers may URL encode this value. | 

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

# **suspend_oidc_provider**
> suspend_oidc_provider(project_id, idp_id)

Suspend OIDC Provider

Allows a user to indicate that an OIDC provider is no longer trusted in a root project. This operation applies for
  the project which owns the access policy being used. This operation can be reversed via `resumeOidcProvider`. This
  operation provides a reversible way to turn off token exchange for identity tokens from an OIDC provider. Access
  control is fine-grained based on the project which contains the OIDC provider.

The auth token's access policy must allow `action:use/suspendOidcProvider`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.stsv1
from equinix.services.stsv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://sts.eqix.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.stsv1.Configuration(
    host = "https://sts.eqix.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): bearerAuth
configuration = equinix.services.stsv1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.stsv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.stsv1.V1OidcProviderApi(api_client)
    project_id = 'project_id_example' # str | Globally unique identifier of a project. Callers may URL encode this value.
    idp_id = 'idp_id_example' # str | Uniquely identifies a trusted Identity Provider within a root project. Callers may URL encode this value.

    try:
        # Suspend OIDC Provider
        api_instance.suspend_oidc_provider(project_id, idp_id)
    except Exception as e:
        print("Exception when calling V1OidcProviderApi->suspend_oidc_provider: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **str**| Globally unique identifier of a project. Callers may URL encode this value. | 
 **idp_id** | **str**| Uniquely identifies a trusted Identity Provider within a root project. Callers may URL encode this value. | 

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

