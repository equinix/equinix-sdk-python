# equinix.services.diloav1.PrivateBetaAccessApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_private_beta_access_request**](PrivateBetaAccessApi.md#create_private_beta_access_request) | **POST** /diloa/v1/privateBetaAccess | Create private beta access request
[**is_private_beta_allowed**](PrivateBetaAccessApi.md#is_private_beta_allowed) | **GET** /diloa/v1/privateBetaAccess | Check private beta permission


# **create_private_beta_access_request**
> create_private_beta_access_request(private_beta_access_request)

Create private beta access request

Creates a request for an access to private beta Digital LOA Manager.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.diloav1
from equinix.services.diloav1.models.private_beta_access_request import PrivateBetaAccessRequest
from equinix.services.diloav1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.diloav1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.diloav1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.diloav1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.diloav1.PrivateBetaAccessApi(api_client)
    private_beta_access_request = equinix.services.diloav1.PrivateBetaAccessRequest() # PrivateBetaAccessRequest | 

    try:
        # Create private beta access request
        api_instance.create_private_beta_access_request(private_beta_access_request)
    except Exception as e:
        print("Exception when calling PrivateBetaAccessApi->create_private_beta_access_request: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **private_beta_access_request** | [**PrivateBetaAccessRequest**](PrivateBetaAccessRequest.md)|  | 

### Return type

void (empty response body)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Private Beta Access Request Sent |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**500** | Something went wrong please contact customer service. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **is_private_beta_allowed**
> PrivateBetaPermission is_private_beta_allowed()

Check private beta permission

Checks if the user is authorized to use Digital LOA Manager private beta.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.diloav1
from equinix.services.diloav1.models.private_beta_permission import PrivateBetaPermission
from equinix.services.diloav1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.diloav1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.diloav1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.diloav1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.diloav1.PrivateBetaAccessApi(api_client)

    try:
        # Check private beta permission
        api_response = api_instance.is_private_beta_allowed()
        print("The response of PrivateBetaAccessApi->is_private_beta_allowed:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PrivateBetaAccessApi->is_private_beta_allowed: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**PrivateBetaPermission**](PrivateBetaPermission.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Returns private beta permission |  -  |
**401** | Unauthorized |  -  |
**500** | Something went wrong please contact customer service. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

