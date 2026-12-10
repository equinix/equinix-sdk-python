# equinix.services.stsv1.V1PreAuthApi

All URIs are relative to *https://sts.eqix.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**generate_sts_token**](V1PreAuthApi.md#generate_sts_token) | **POST** /v1/token | generate sts token
[**get_jwks**](V1PreAuthApi.md#get_jwks) | **GET** /jwks | Get JSON Web Key Set
[**get_open_id_configuration**](V1PreAuthApi.md#get_open_id_configuration) | **GET** /.well-known/openid-configuration | Get Well-Known OpenID Configuration
[**list_access_policies_granted**](V1PreAuthApi.md#list_access_policies_granted) | **POST** /v1/accessPoliciesGranted | List Access Policies Granted


# **generate_sts_token**
> TokenResponse generate_sts_token(grant_type, scope=scope, subject_token=subject_token, subject_token_type=subject_token_type)

generate sts token

An OAuth 2.0 token endpoint supporting RFC 8693 token exchange, used to exchange an OIDC ID token issued by a trusted OIDC provider to a trusted client for an access token that can be used access other Equinix product APIs.

### Example

* Basic Authentication (clientCredentials):

```python
import equinix.services.stsv1
from equinix.services.stsv1.models.token_request_grant_type import TokenRequestGrantType
from equinix.services.stsv1.models.token_request_subject_token_type import TokenRequestSubjectTokenType
from equinix.services.stsv1.models.token_response import TokenResponse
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

# Configure HTTP basic authorization: clientCredentials
configuration = equinix.services.stsv1.Configuration(
    username = os.environ["USERNAME"],
    password = os.environ["PASSWORD"]
)

# Enter a context with an instance of the API client
with equinix.services.stsv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.stsv1.V1PreAuthApi(api_client)
    grant_type = equinix.services.stsv1.TokenRequestGrantType() # TokenRequestGrantType | 
    scope = 'scope_example' # str | Requested scope for the access token. (optional)
    subject_token = 'subject_token_example' # str | The ID token to exchange. (optional)
    subject_token_type = equinix.services.stsv1.TokenRequestSubjectTokenType() # TokenRequestSubjectTokenType |  (optional)

    try:
        # generate sts token
        api_response = api_instance.generate_sts_token(grant_type, scope=scope, subject_token=subject_token, subject_token_type=subject_token_type)
        print("The response of V1PreAuthApi->generate_sts_token:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1PreAuthApi->generate_sts_token: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **grant_type** | [**TokenRequestGrantType**](TokenRequestGrantType.md)|  | 
 **scope** | **str**| Requested scope for the access token. | [optional] 
 **subject_token** | **str**| The ID token to exchange. | [optional] 
 **subject_token_type** | [**TokenRequestSubjectTokenType**](TokenRequestSubjectTokenType.md)|  | [optional] 

### Return type

[**TokenResponse**](TokenResponse.md)

### Authorization

[clientCredentials](../README.md#clientCredentials)

### HTTP request headers

 - **Content-Type**: application/x-www-form-urlencoded
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success |  -  |
**400** | Invalid input |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_jwks**
> JwksResponse get_jwks()

Get JSON Web Key Set

Returns the JSON Web Key Set used to verify tokens issued by this service.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.stsv1
from equinix.services.stsv1.models.jwks_response import JwksResponse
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
    api_instance = equinix.services.stsv1.V1PreAuthApi(api_client)

    try:
        # Get JSON Web Key Set
        api_response = api_instance.get_jwks()
        print("The response of V1PreAuthApi->get_jwks:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1PreAuthApi->get_jwks: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**JwksResponse**](JwksResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_open_id_configuration**
> OpenIdConfiguration get_open_id_configuration()

Get Well-Known OpenID Configuration

Returns the OpenID Connect discovery document for this service.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.stsv1
from equinix.services.stsv1.models.open_id_configuration import OpenIdConfiguration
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
    api_instance = equinix.services.stsv1.V1PreAuthApi(api_client)

    try:
        # Get Well-Known OpenID Configuration
        api_response = api_instance.get_open_id_configuration()
        print("The response of V1PreAuthApi->get_open_id_configuration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1PreAuthApi->get_open_id_configuration: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**OpenIdConfiguration**](OpenIdConfiguration.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_access_policies_granted**
> ListAccessPoliciesGrantedOutput list_access_policies_granted(list_policies_granted_input)

List Access Policies Granted

Lists the access policies granted to the subject identified by the given token within a project.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import equinix.services.stsv1
from equinix.services.stsv1.models.list_access_policies_granted_output import ListAccessPoliciesGrantedOutput
from equinix.services.stsv1.models.list_policies_granted_input import ListPoliciesGrantedInput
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
    api_instance = equinix.services.stsv1.V1PreAuthApi(api_client)
    list_policies_granted_input = equinix.services.stsv1.ListPoliciesGrantedInput() # ListPoliciesGrantedInput | 

    try:
        # List Access Policies Granted
        api_response = api_instance.list_access_policies_granted(list_policies_granted_input)
        print("The response of V1PreAuthApi->list_access_policies_granted:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V1PreAuthApi->list_access_policies_granted: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **list_policies_granted_input** | [**ListPoliciesGrantedInput**](ListPoliciesGrantedInput.md)|  | 

### Return type

[**ListAccessPoliciesGrantedOutput**](ListAccessPoliciesGrantedOutput.md)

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

