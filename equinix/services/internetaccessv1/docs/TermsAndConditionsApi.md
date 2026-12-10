# equinix.services.internetaccessv1.TermsAndConditionsApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_terms_and_conditions**](TermsAndConditionsApi.md#get_terms_and_conditions) | **GET** /internetAccess/v1/terms | Retrieve terms and conditions


# **get_terms_and_conditions**
> TermsAndConditionsPage get_terms_and_conditions(account_account_number, location_ibx, connectivity_source_type, product, offset=offset, limit=limit, type=type, language=language)

Retrieve terms and conditions

Returns Terms And Conditions as HTML text


### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.internetaccessv1
from equinix.services.internetaccessv1.models.get_terms_and_conditions_connectivity_source_type_parameter import GetTermsAndConditionsConnectivitySourceTypeParameter
from equinix.services.internetaccessv1.models.get_terms_and_conditions_product_parameter import GetTermsAndConditionsProductParameter
from equinix.services.internetaccessv1.models.get_terms_and_conditions_type_parameter import GetTermsAndConditionsTypeParameter
from equinix.services.internetaccessv1.models.terms_and_conditions_page import TermsAndConditionsPage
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
    api_instance = equinix.services.internetaccessv1.TermsAndConditionsApi(api_client)
    account_account_number = '123111232' # str | Account number
    location_ibx = 'CH2' # str | IBX code for given location
    connectivity_source_type = equinix.services.internetaccessv1.GetTermsAndConditionsConnectivitySourceTypeParameter() # GetTermsAndConditionsConnectivitySourceTypeParameter | Connectivity source type
    product = equinix.services.internetaccessv1.GetTermsAndConditionsProductParameter() # GetTermsAndConditionsProductParameter | Product
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 50 # int | Max number of returned results (optional) (default to 50)
    type = equinix.services.internetaccessv1.GetTermsAndConditionsTypeParameter() # GetTermsAndConditionsTypeParameter | Agreement type (optional)
    language = 'en' # str | 2 letter ISO 639-1 language code (optional) (default to 'en')

    try:
        # Retrieve terms and conditions
        api_response = api_instance.get_terms_and_conditions(account_account_number, location_ibx, connectivity_source_type, product, offset=offset, limit=limit, type=type, language=language)
        print("The response of TermsAndConditionsApi->get_terms_and_conditions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TermsAndConditionsApi->get_terms_and_conditions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_account_number** | **str**| Account number | 
 **location_ibx** | **str**| IBX code for given location | 
 **connectivity_source_type** | [**GetTermsAndConditionsConnectivitySourceTypeParameter**](.md)| Connectivity source type | 
 **product** | [**GetTermsAndConditionsProductParameter**](.md)| Product | 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Max number of returned results | [optional] [default to 50]
 **type** | [**GetTermsAndConditionsTypeParameter**](.md)| Agreement type | [optional] 
 **language** | **str**| 2 letter ISO 639-1 language code | [optional] [default to &#39;en&#39;]

### Return type

[**TermsAndConditionsPage**](TermsAndConditionsPage.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Terms and conditions HTML string |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

