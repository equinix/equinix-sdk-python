# equinix.services.internetaccessv1.PricesApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**search_prices**](PricesApi.md#search_prices) | **POST** /internetAccess/v1/prices/search | Search EIA prices


# **search_prices**
> PriceSearchResponse search_prices(filter_body, offset=offset, limit=limit)

Search EIA prices

Search Equinix Internet Access prices by criteria. Currency depends on the billing account. Internally prices are processed according to ISO 4217 standard. Prices are returned as numbers. If for any reason a product or its part is provided for free, then it will be listed in the response with a price of 0.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.internetaccessv1
from equinix.services.internetaccessv1.models.filter_body import FilterBody
from equinix.services.internetaccessv1.models.price_search_response import PriceSearchResponse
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
    api_instance = equinix.services.internetaccessv1.PricesApi(api_client)
    filter_body = equinix.services.internetaccessv1.FilterBody() # FilterBody | 
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 50 # int | Max number of returned results (optional) (default to 50)

    try:
        # Search EIA prices
        api_response = api_instance.search_prices(filter_body, offset=offset, limit=limit)
        print("The response of PricesApi->search_prices:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PricesApi->search_prices: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **filter_body** | [**FilterBody**](FilterBody.md)|  | 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Max number of returned results | [optional] [default to 50]

### Return type

[**PriceSearchResponse**](PriceSearchResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful operation |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Bad Request |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

