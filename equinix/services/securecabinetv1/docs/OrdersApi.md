# equinix.services.securecabinetv1.OrdersApi

All URIs are relative to *https://virtserver.swaggerhub.com/equinix-api/secure-cab-express-external-api/1.0.0*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_order**](OrdersApi.md#create_order) | **POST** /securecabinet/v1/orders | Order a new Secure Cabinet deployment


# **create_order**
> OrderCreateResponse create_order(order_create_request, idempotency_key=idempotency_key)

Order a new Secure Cabinet deployment

Order a new Secure Cabinet deployment and recommended additional products at IBX data centers worldwide.


### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.securecabinetv1
from equinix.services.securecabinetv1.models.order_create_request import OrderCreateRequest
from equinix.services.securecabinetv1.models.order_create_response import OrderCreateResponse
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
    api_instance = equinix.services.securecabinetv1.OrdersApi(api_client)
    order_create_request = equinix.services.securecabinetv1.OrderCreateRequest() # OrderCreateRequest | 
    idempotency_key = 'idempotency_key_example' # str | Optional, caller-provided unique token that makes order creation idempotent. When supplied, retrying the same request with the same key returns the original order result instead of creating a duplicate order. Reusing the same key with a materially different request payload results in a 409 Conflict response.  (optional)

    try:
        # Order a new Secure Cabinet deployment
        api_response = api_instance.create_order(order_create_request, idempotency_key=idempotency_key)
        print("The response of OrdersApi->create_order:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrdersApi->create_order: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_create_request** | [**OrderCreateRequest**](OrderCreateRequest.md)|  | 
 **idempotency_key** | **str**| Optional, caller-provided unique token that makes order creation idempotent. When supplied, retrying the same request with the same key returns the original order result instead of creating a duplicate order. Reusing the same key with a materially different request payload results in a 409 Conflict response.  | [optional] 

### Return type

[**OrderCreateResponse**](OrderCreateResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Generated Order Number |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**409** | The supplied Idempotency-Key was already used with a materially different request payload.  |  -  |
**422** | Input validation error |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

