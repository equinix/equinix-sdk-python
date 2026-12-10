# equinix.services.ordersv2.OrdersApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**add_notes_to_an_order**](OrdersApi.md#add_notes_to_an_order) | **POST** /colocations/v2/orders/{orderId}/notes | Add notes to an order
[**cancel_an_order**](OrdersApi.md#cancel_an_order) | **POST** /colocations/v2/orders/{orderId}/cancel | Cancel an order
[**g_et_order_details**](OrdersApi.md#g_et_order_details) | **GET** /colocations/v2/orders/{orderId} | Retrieve an order
[**reply_to_an_order_negotiation**](OrdersApi.md#reply_to_an_order_negotiation) | **POST** /colocations/v2/orders/{orderId}/negotiations | Reply to an order negotiation
[**retrieve_order_negotiations**](OrdersApi.md#retrieve_order_negotiations) | **GET** /colocations/v2/orders/{orderId}/negotiations | Retrieve order negotiations


# **add_notes_to_an_order**
> add_notes_to_an_order(order_id, note_request=note_request)

Add notes to an order

This method adds notes to an order by its ID for a user with permission to view this request.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.ordersv2
from equinix.services.ordersv2.models.note_request import NoteRequest
from equinix.services.ordersv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.ordersv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.ordersv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.ordersv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.ordersv2.OrdersApi(api_client)
    order_id = '{orderId}' # str | Identifier of the order
    note_request = {"text":"problem description","attachments":[{"id":"abae6f8c-e168-11ea-87d0-0242ac130003","name":"problem_attachments"}]} # NoteRequest | The Order Id to be updated (optional)

    try:
        # Add notes to an order
        api_instance.add_notes_to_an_order(order_id, note_request=note_request)
    except Exception as e:
        print("Exception when calling OrdersApi->add_notes_to_an_order: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**| Identifier of the order | 
 **note_request** | [**NoteRequest**](NoteRequest.md)| The Order Id to be updated | [optional] 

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
**202** | Accepted |  * Location - Location of an order \&quot;/orders/1-23232322\&quot; <br>  |
**204** | No content |  * Location - Location of an order \&quot;/orders/1-23232322\&quot; <br>  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**405** | Method Not allowed |  -  |
**409** | Conflict |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cancel_an_order**
> cancel_an_order(order_id, cancel_request)

Cancel an order

This method cancels an order by its ID for a user with permission to view this request.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.ordersv2
from equinix.services.ordersv2.models.cancel_request import CancelRequest
from equinix.services.ordersv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.ordersv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.ordersv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.ordersv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.ordersv2.OrdersApi(api_client)
    order_id = 'order_id_example' # str | Identifier of the order
    cancel_request = equinix.services.ordersv2.CancelRequest() # CancelRequest | The Orders to be cancelled

    try:
        # Cancel an order
        api_instance.cancel_an_order(order_id, cancel_request)
    except Exception as e:
        print("Exception when calling OrdersApi->cancel_an_order: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**| Identifier of the order | 
 **cancel_request** | [**CancelRequest**](CancelRequest.md)| The Orders to be cancelled | 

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
**202** | Accepted |  * Location - Location of an order \&quot;/orders/1-23232322\&quot; <br>  |
**204** | No content |  * Location - Location of an order \&quot;/orders/1-23232322\&quot; <br>  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**405** | Method Not allowed |  -  |
**409** | Conflict |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **g_et_order_details**
> Orders g_et_order_details(order_id, ibxs=ibxs)

Retrieve an order

This method retrieves an order by its ID for a user with permission to view this request.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.ordersv2
from equinix.services.ordersv2.models.orders import Orders
from equinix.services.ordersv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.ordersv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.ordersv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.ordersv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.ordersv2.OrdersApi(api_client)
    order_id = 'order_id_example' # str | Identifier of the Order
    ibxs = ['SG1'] # List[str] | List of IBXs to be filtered (optional)

    try:
        # Retrieve an order
        api_response = api_instance.g_et_order_details(order_id, ibxs=ibxs)
        print("The response of OrdersApi->g_et_order_details:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrdersApi->g_et_order_details: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**| Identifier of the Order | 
 **ibxs** | [**List[str]**](str.md)| List of IBXs to be filtered | [optional] 

### Return type

[**Orders**](Orders.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**405** | Method Not allowed |  -  |
**409** | Conflict |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **reply_to_an_order_negotiation**
> reply_to_an_order_negotiation(order_id, negotiations_request=negotiations_request)

Reply to an order negotiation

This method approves or rejects an order negotiation for a user with permission to view this request.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.ordersv2
from equinix.services.ordersv2.models.negotiations_request import NegotiationsRequest
from equinix.services.ordersv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.ordersv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.ordersv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.ordersv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.ordersv2.OrdersApi(api_client)
    order_id = '{orderId}' # str | Identifier of the order
    negotiations_request = {"referenceId":"4-9091830","action":"APPROVE"} # NegotiationsRequest | The action to be taken for an order negotiation (optional)

    try:
        # Reply to an order negotiation
        api_instance.reply_to_an_order_negotiation(order_id, negotiations_request=negotiations_request)
    except Exception as e:
        print("Exception when calling OrdersApi->reply_to_an_order_negotiation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**| Identifier of the order | 
 **negotiations_request** | [**NegotiationsRequest**](NegotiationsRequest.md)| The action to be taken for an order negotiation | [optional] 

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
**202** | Accepted |  * Location - Location of an order \&quot;/orders/1-23232322\&quot; <br>  |
**204** | No content |  * Location - Location of an order \&quot;/orders/1-23232322\&quot; <br>  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**409** | Conflict |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **retrieve_order_negotiations**
> List[Negotiations] retrieve_order_negotiations(order_id)

Retrieve order negotiations

This method retrieves order negotiations by its ID for a user with permission to view this request.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.ordersv2
from equinix.services.ordersv2.models.negotiations import Negotiations
from equinix.services.ordersv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.ordersv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.ordersv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.ordersv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.ordersv2.OrdersApi(api_client)
    order_id = '{orderId}' # str | Identifier of the order

    try:
        # Retrieve order negotiations
        api_response = api_instance.retrieve_order_negotiations(order_id)
        print("The response of OrdersApi->retrieve_order_negotiations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrdersApi->retrieve_order_negotiations: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**| Identifier of the order | 

### Return type

[**List[Negotiations]**](Negotiations.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | List of negotiations messages |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**409** | Conflict |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

