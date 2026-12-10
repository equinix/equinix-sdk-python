# equinix.services.accesstokenv1.OAuth2TokenApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_o_auth2_access_token**](OAuth2TokenApi.md#get_o_auth2_access_token) | **POST** /oauth2/v1/token | Generate New Access Token
[**refresh_o_auth2_access_token**](OAuth2TokenApi.md#refresh_o_auth2_access_token) | **POST** /oauth2/v1/refreshaccesstoken | Renew Access Tokens


# **get_o_auth2_access_token**
> Oauth2TokenResponse get_o_auth2_access_token(payload)

Generate New Access Token

This API handles authentication and authorization of the API developer. It returns an access_token which would be valid for 60 minutes. The user account will get locked after 5 successive invalid attempts.


### Example


```python
import equinix.services.accesstokenv1
from equinix.services.accesstokenv1.models.oauth2_token_request import Oauth2TokenRequest
from equinix.services.accesstokenv1.models.oauth2_token_response import Oauth2TokenResponse
from equinix.services.accesstokenv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.accesstokenv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.accesstokenv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.accesstokenv1.OAuth2TokenApi(api_client)
    payload = equinix.services.accesstokenv1.Oauth2TokenRequest() # Oauth2TokenRequest | Request token json payload

    try:
        # Generate New Access Token
        api_response = api_instance.get_o_auth2_access_token(payload)
        print("The response of OAuth2TokenApi->get_o_auth2_access_token:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OAuth2TokenApi->get_o_auth2_access_token: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **payload** | [**Oauth2TokenRequest**](Oauth2TokenRequest.md)| Request token json payload | 

### Return type

[**Oauth2TokenResponse**](Oauth2TokenResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Oauth2 token |  -  |
**400** | Please enter a valid client id/client secret/username/password and try again. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **refresh_o_auth2_access_token**
> Oauth2TokenResponse refresh_o_auth2_access_token(payload)

Renew Access Tokens

Use this API to refresh an access token using its refresh token. A valid refresh token is needed to retrieve a new access_token.


### Example


```python
import equinix.services.accesstokenv1
from equinix.services.accesstokenv1.models.oauth2_refresh_token_request import Oauth2RefreshTokenRequest
from equinix.services.accesstokenv1.models.oauth2_token_response import Oauth2TokenResponse
from equinix.services.accesstokenv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.accesstokenv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.accesstokenv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.accesstokenv1.OAuth2TokenApi(api_client)
    payload = equinix.services.accesstokenv1.Oauth2RefreshTokenRequest() # Oauth2RefreshTokenRequest | Refresh token json payload.

    try:
        # Renew Access Tokens
        api_response = api_instance.refresh_o_auth2_access_token(payload)
        print("The response of OAuth2TokenApi->refresh_o_auth2_access_token:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OAuth2TokenApi->refresh_o_auth2_access_token: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **payload** | [**Oauth2RefreshTokenRequest**](Oauth2RefreshTokenRequest.md)| Refresh token json payload. | 

### Return type

[**Oauth2TokenResponse**](Oauth2TokenResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful refresh Oauth2 token |  -  |
**400** | Please enter valid client id/client secrent/refresh token and try again. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

