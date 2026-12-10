# equinix.services.shipmentsv1.ShipmentApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_location**](ShipmentApi.md#get_location) | **GET** /v1/orders/shipment/locations | Get Locations(ibx, cage) Details for Shipment  Based on Place Shipment Permission for User
[**outbound_shipment_submit**](ShipmentApi.md#outbound_shipment_submit) | **POST** /v1/orders/shipment/outbound | Created Outbound Shipment.
[**shipment_inbound**](ShipmentApi.md#shipment_inbound) | **POST** /v1/orders/shipment/inbound | Inbound Shipment Order
[**shipment_pending**](ShipmentApi.md#shipment_pending) | **POST** /v1/orders/shipment/pendingStorage | Pending Storage Order


# **get_location**
> GetLocation200Response get_location(authorization, detail=detail, ibxs=ibxs, cages=cages)

Get Locations(ibx, cage) Details for Shipment  Based on Place Shipment Permission for User

This API is use to check user's permission's & access to ibx

### Example


```python
import equinix.services.shipmentsv1
from equinix.services.shipmentsv1.models.get_location200_response import GetLocation200Response
from equinix.services.shipmentsv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.shipmentsv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.shipmentsv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.shipmentsv1.ShipmentApi(api_client)
    authorization = 'authorization_example' # str | Specify the Access token with prefix 'Bearer'.
    detail = True # bool | When enable this flag returns detailed permission with Cage & Cabinets. Default value is false (optional)
    ibxs = 'ibxs_example' # str |  (optional)
    cages = 'cages_example' # str |  (optional)

    try:
        # Get Locations(ibx, cage) Details for Shipment  Based on Place Shipment Permission for User
        api_response = api_instance.get_location(authorization, detail=detail, ibxs=ibxs, cages=cages)
        print("The response of ShipmentApi->get_location:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ShipmentApi->get_location: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authorization** | **str**| Specify the Access token with prefix &#39;Bearer&#39;. | 
 **detail** | **bool**| When enable this flag returns detailed permission with Cage &amp; Cabinets. Default value is false | [optional] 
 **ibxs** | **str**|  | [optional] 
 **cages** | **str**|  | [optional] 

### Return type

[**GetLocation200Response**](GetLocation200Response.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Return list of Ibx, Cage, Cabinets where user has access |  -  |
**400** | Http Bad Request |  -  |
**403** | Http Authorization Error |  -  |
**500** | Http Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **outbound_shipment_submit**
> ShipmentOrderResponse outbound_shipment_submit(authorization, body=body)

Created Outbound Shipment.

This API is used to submit an Outbound Shipment order.

### Example


```python
import equinix.services.shipmentsv1
from equinix.services.shipmentsv1.models.outbound_shipment_request import OutboundShipmentRequest
from equinix.services.shipmentsv1.models.shipment_order_response import ShipmentOrderResponse
from equinix.services.shipmentsv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.shipmentsv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.shipmentsv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.shipmentsv1.ShipmentApi(api_client)
    authorization = 'authorization_example' # str | Specify the Access token with prefix 'Bearer'.
    body = equinix.services.shipmentsv1.OutboundShipmentRequest() # OutboundShipmentRequest |  (optional)

    try:
        # Created Outbound Shipment.
        api_response = api_instance.outbound_shipment_submit(authorization, body=body)
        print("The response of ShipmentApi->outbound_shipment_submit:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ShipmentApi->outbound_shipment_submit: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authorization** | **str**| Specify the Access token with prefix &#39;Bearer&#39;. | 
 **body** | [**OutboundShipmentRequest**](OutboundShipmentRequest.md)|  | [optional] 

### Return type

[**ShipmentOrderResponse**](ShipmentOrderResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created Outbound Shipment Order Successfully |  -  |
**400** | Http Bad Request |  -  |
**403** | Http Authorization Error |  -  |
**500** | Http Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **shipment_inbound**
> ShipmentOrderResponse shipment_inbound(authorization, body=body)

Inbound Shipment Order

This API is used to submit an Inbound Shipment order.

### Example


```python
import equinix.services.shipmentsv1
from equinix.services.shipmentsv1.models.inbound_shipment_request import InboundShipmentRequest
from equinix.services.shipmentsv1.models.shipment_order_response import ShipmentOrderResponse
from equinix.services.shipmentsv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.shipmentsv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.shipmentsv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.shipmentsv1.ShipmentApi(api_client)
    authorization = 'authorization_example' # str | Specify the Access token with prefix 'Bearer'.
    body = equinix.services.shipmentsv1.InboundShipmentRequest() # InboundShipmentRequest |  (optional)

    try:
        # Inbound Shipment Order
        api_response = api_instance.shipment_inbound(authorization, body=body)
        print("The response of ShipmentApi->shipment_inbound:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ShipmentApi->shipment_inbound: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authorization** | **str**| Specify the Access token with prefix &#39;Bearer&#39;. | 
 **body** | [**InboundShipmentRequest**](InboundShipmentRequest.md)|  | [optional] 

### Return type

[**ShipmentOrderResponse**](ShipmentOrderResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created Inbound Shipment Order Successfully |  -  |
**400** | Http Bad Request |  -  |
**403** | Http Authorization Error |  -  |
**500** | Http Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **shipment_pending**
> List[PendingStorageOrderResponseInner] shipment_pending(authorization, body=body)

Pending Storage Order

This API is used to submit the Pending Inbound Shipment order.

### Example


```python
import equinix.services.shipmentsv1
from equinix.services.shipmentsv1.models.pending_storage_order_response_inner import PendingStorageOrderResponseInner
from equinix.services.shipmentsv1.models.pending_storage_request import PendingStorageRequest
from equinix.services.shipmentsv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.shipmentsv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.shipmentsv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.shipmentsv1.ShipmentApi(api_client)
    authorization = 'authorization_example' # str | Specify the Access token with prefix 'Bearer'.
    body = equinix.services.shipmentsv1.PendingStorageRequest() # PendingStorageRequest |  (optional)

    try:
        # Pending Storage Order
        api_response = api_instance.shipment_pending(authorization, body=body)
        print("The response of ShipmentApi->shipment_pending:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ShipmentApi->shipment_pending: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authorization** | **str**| Specify the Access token with prefix &#39;Bearer&#39;. | 
 **body** | [**PendingStorageRequest**](PendingStorageRequest.md)|  | [optional] 

### Return type

[**List[PendingStorageOrderResponseInner]**](PendingStorageOrderResponseInner.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created Pending Shipment Order Successfully |  -  |
**400** | Http Bad Request |  -  |
**403** | Http Authorization Error |  -  |
**500** | Http Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

