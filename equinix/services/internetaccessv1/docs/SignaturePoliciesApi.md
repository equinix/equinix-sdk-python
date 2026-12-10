# equinix.services.internetaccessv1.SignaturePoliciesApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_signature_policies**](SignaturePoliciesApi.md#get_signature_policies) | **GET** /internetAccess/v1/signaturePolicies | List signature policies


# **get_signature_policies**
> SignaturePoliciesPage get_signature_policies(offset=offset, limit=limit, location_country_code=location_country_code)

List signature policies

Returns list of signature policies as JSON object list


### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.internetaccessv1
from equinix.services.internetaccessv1.models.signature_policies_page import SignaturePoliciesPage
from equinix.services.internetaccessv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.internetaccessv1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.internetaccessv1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.internetaccessv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.internetaccessv1.SignaturePoliciesApi(api_client)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 50 # int | Max number of returned results (optional) (default to 50)
    location_country_code = 'US' # str | Country code (optional)

    try:
        # List signature policies
        api_response = api_instance.get_signature_policies(offset=offset, limit=limit, location_country_code=location_country_code)
        print("The response of SignaturePoliciesApi->get_signature_policies:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SignaturePoliciesApi->get_signature_policies: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Max number of returned results | [optional] [default to 50]
 **location_country_code** | **str**| Country code | [optional] 

### Return type

[**SignaturePoliciesPage**](SignaturePoliciesPage.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Signature policies list |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

