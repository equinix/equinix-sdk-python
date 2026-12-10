# equinix.services.orderhistoryv1.RetrieveOrdersApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**g_et_retrieve_orders_locations_**](RetrieveOrdersApi.md#g_et_retrieve_orders_locations_) | **GET** /v1/retrieve-orders/locations | Retrieve order permissible IBX locations
[**p_ost_orders_history**](RetrieveOrdersApi.md#p_ost_orders_history) | **POST** /v1/retrieve-orders | Search Orders History


# **g_et_retrieve_orders_locations_**
> List[PermissibleLocation] g_et_retrieve_orders_locations_(authorization)

Retrieve order permissible IBX locations

The API returns locations (IBXs and Cages) where the user's organization has a presence. The user may be able to view orders related to these locations, depending on their permissions.

### Example


```python
import equinix.services.orderhistoryv1
from equinix.services.orderhistoryv1.models.permissible_location import PermissibleLocation
from equinix.services.orderhistoryv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.orderhistoryv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.orderhistoryv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.orderhistoryv1.RetrieveOrdersApi(api_client)
    authorization = 'authorization_example' # str | Specify the Access token with prefix 'Bearer'.

    try:
        # Retrieve order permissible IBX locations
        api_response = api_instance.g_et_retrieve_orders_locations_(authorization)
        print("The response of RetrieveOrdersApi->g_et_retrieve_orders_locations_:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RetrieveOrdersApi->g_et_retrieve_orders_locations_: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authorization** | **str**| Specify the Access token with prefix &#39;Bearer&#39;. | 

### Return type

[**List[PermissibleLocation]**](PermissibleLocation.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | IBX and cage location details where  customer has access to view service history of organization.  |  -  |
**400** | Http Bad Request |  -  |
**403** | Http Authorization Error |  -  |
**500** | Http Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **p_ost_orders_history**
> OrderHistoryResponse p_ost_orders_history(authorization, body=body)

Search Orders History

Based on filtering criteria, this method returns a list of orders from the last 12 months for IBX locations where the user has permissions.

### Example


```python
import equinix.services.orderhistoryv1
from equinix.services.orderhistoryv1.models.order_history_response import OrderHistoryResponse
from equinix.services.orderhistoryv1.models.orderhistoryapirequest import Orderhistoryapirequest
from equinix.services.orderhistoryv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.orderhistoryv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.orderhistoryv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.orderhistoryv1.RetrieveOrdersApi(api_client)
    authorization = 'authorization_example' # str | Specify the Access token with prefix 'Bearer'.
    body = equinix.services.orderhistoryv1.Orderhistoryapirequest() # Orderhistoryapirequest |  (optional)

    try:
        # Search Orders History
        api_response = api_instance.p_ost_orders_history(authorization, body=body)
        print("The response of RetrieveOrdersApi->p_ost_orders_history:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RetrieveOrdersApi->p_ost_orders_history: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authorization** | **str**| Specify the Access token with prefix &#39;Bearer&#39;. | 
 **body** | [**Orderhistoryapirequest**](Orderhistoryapirequest.md)|  | [optional] 

### Return type

[**OrderHistoryResponse**](OrderHistoryResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**400** | Http Bad Request |  -  |
**403** | Http Authorization Error |  -  |
**500** | Http Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

