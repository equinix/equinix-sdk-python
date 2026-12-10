# equinix.services.quotesv2.QuoteApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**retrieve_a_quote**](QuoteApi.md#retrieve_a_quote) | **GET** /v2/quotes/{quoteId} | Retrieve a quote


# **retrieve_a_quote**
> QuoteResponse retrieve_a_quote(quote_id, ibxs=ibxs)

Retrieve a quote

This method retrieves a specific quote by its ID for a user with appropriate viewing permission.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.quotesv2
from equinix.services.quotesv2.models.quote_response import QuoteResponse
from equinix.services.quotesv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.quotesv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.quotesv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.quotesv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.quotesv2.QuoteApi(api_client)
    quote_id = 'quote_id_example' # str | Identifier of the quote
    ibxs = ['SG1'] # List[str] | List of IBXs to be filtered (optional)

    try:
        # Retrieve a quote
        api_response = api_instance.retrieve_a_quote(quote_id, ibxs=ibxs)
        print("The response of QuoteApi->retrieve_a_quote:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling QuoteApi->retrieve_a_quote: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **quote_id** | **str**| Identifier of the quote | 
 **ibxs** | [**List[str]**](str.md)| List of IBXs to be filtered | [optional] 

### Return type

[**QuoteResponse**](QuoteResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

