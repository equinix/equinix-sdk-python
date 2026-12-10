# equinix.services.securecabinetv1.AvailabilityApi

All URIs are relative to *https://virtserver.swaggerhub.com/equinix-api/secure-cab-express-external-api/1.0.0*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_products_availability**](AvailabilityApi.md#get_products_availability) | **GET** /securecabinet/v1/availability/{accountNumber} | Secure Cabinet availability.


# **get_products_availability**
> List[ProductsAvailability] get_products_availability(account_number)

Secure Cabinet availability.

Returns the availability of Secure Cabinets and recommended additional products for provided billing account.


### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.securecabinetv1
from equinix.services.securecabinetv1.models.products_availability import ProductsAvailability
from equinix.services.securecabinetv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://virtserver.swaggerhub.com/equinix-api/secure-cab-express-external-api/1.0.0
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.securecabinetv1.Configuration(
    host = "https://virtserver.swaggerhub.com/equinix-api/secure-cab-express-external-api/1.0.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.securecabinetv1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.securecabinetv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.securecabinetv1.AvailabilityApi(api_client)
    account_number = 'account_number_example' # str | Billing Account Number.

    try:
        # Secure Cabinet availability.
        api_response = api_instance.get_products_availability(account_number)
        print("The response of AvailabilityApi->get_products_availability:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AvailabilityApi->get_products_availability: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_number** | **str**| Billing Account Number. | 

### Return type

[**List[ProductsAvailability]**](ProductsAvailability.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Products availability details. |  -  |
**401** | Unauthorized |  -  |
**400** | Bad request |  -  |
**403** | Forbidden |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

