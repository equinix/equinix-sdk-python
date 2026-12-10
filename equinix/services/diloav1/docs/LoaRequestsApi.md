# equinix.services.diloav1.LoaRequestsApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_request**](LoaRequestsApi.md#create_request) | **POST** /diloa/v1/digitalLoas/loaRequests | Create Digital LOA Request


# **create_request**
> create_request(create_loa_request)

Create Digital LOA Request

Creates a Digital LOA request.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.diloav1
from equinix.services.diloav1.models.create_loa_request import CreateLoaRequest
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
    api_instance = equinix.services.diloav1.LoaRequestsApi(api_client)
    create_loa_request = equinix.services.diloav1.CreateLoaRequest() # CreateLoaRequest | 

    try:
        # Create Digital LOA Request
        api_instance.create_request(create_loa_request)
    except Exception as e:
        print("Exception when calling LoaRequestsApi->create_request: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_loa_request** | [**CreateLoaRequest**](CreateLoaRequest.md)|  | 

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
**202** | Digital LOA Request Submitted |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**500** | Something went wrong please contact customer service. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

