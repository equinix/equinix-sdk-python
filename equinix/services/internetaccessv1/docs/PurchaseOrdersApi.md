# equinix.services.internetaccessv1.PurchaseOrdersApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_purchase_order**](PurchaseOrdersApi.md#get_purchase_order) | **GET** /internetAccess/v1/accounts/{accountNumber}/purchaseOrders/{number} | Get specified purchase order
[**get_purchase_orders**](PurchaseOrdersApi.md#get_purchase_orders) | **GET** /internetAccess/v1/accounts/{accountNumber}/purchaseOrders | List purchase orders


# **get_purchase_order**
> PurchaseOrder get_purchase_order(account_number, number)

Get specified purchase order

Returns single purchase order

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.internetaccessv1
from equinix.services.internetaccessv1.models.purchase_order import PurchaseOrder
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
    api_instance = equinix.services.internetaccessv1.PurchaseOrdersApi(api_client)
    account_number = '100013200' # str | Number of account to search by
    number = 'PO-1234567' # str | purchase order number

    try:
        # Get specified purchase order
        api_response = api_instance.get_purchase_order(account_number, number)
        print("The response of PurchaseOrdersApi->get_purchase_order:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PurchaseOrdersApi->get_purchase_order: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_number** | **str**| Number of account to search by | 
 **number** | **str**| purchase order number | 

### Return type

[**PurchaseOrder**](PurchaseOrder.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Purchase orders matching criteria |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_purchase_orders**
> PurchaseOrdersPage get_purchase_orders(account_number, locations_ibx=locations_ibx, category=category, offset=offset, limit=limit)

List purchase orders

List purchase orders

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.internetaccessv1
from equinix.services.internetaccessv1.models.get_purchase_orders_category_parameter import GetPurchaseOrdersCategoryParameter
from equinix.services.internetaccessv1.models.purchase_orders_page import PurchaseOrdersPage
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
    api_instance = equinix.services.internetaccessv1.PurchaseOrdersApi(api_client)
    account_number = '100013200' # str | Number of account to search by
    locations_ibx = 'WA1' # str | IBX code (optional)
    category = INTERCONNECTION # GetPurchaseOrdersCategoryParameter | product category (optional) (default to INTERCONNECTION)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 50 # int | Max number of returned results (optional) (default to 50)

    try:
        # List purchase orders
        api_response = api_instance.get_purchase_orders(account_number, locations_ibx=locations_ibx, category=category, offset=offset, limit=limit)
        print("The response of PurchaseOrdersApi->get_purchase_orders:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PurchaseOrdersApi->get_purchase_orders: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_number** | **str**| Number of account to search by | 
 **locations_ibx** | **str**| IBX code | [optional] 
 **category** | [**GetPurchaseOrdersCategoryParameter**](.md)| product category | [optional] [default to INTERCONNECTION]
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Max number of returned results | [optional] [default to 50]

### Return type

[**PurchaseOrdersPage**](PurchaseOrdersPage.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Purchase orders matching criteria |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

