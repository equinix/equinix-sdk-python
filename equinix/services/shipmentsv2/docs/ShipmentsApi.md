# equinix.services.shipmentsv2.ShipmentsApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**schedule_inbound_or_outbound_shipment**](ShipmentsApi.md#schedule_inbound_or_outbound_shipment) | **POST** /colocations/v2/orders/shipments | Schedule inbound or outbound shipment
[**update_inbound_or_outbound_shipment**](ShipmentsApi.md#update_inbound_or_outbound_shipment) | **PATCH** /colocations/v2/orders/shipments/{orderId} | Update inbound or outbound shipment


# **schedule_inbound_or_outbound_shipment**
> schedule_inbound_or_outbound_shipment(shipment_create=shipment_create)

Schedule inbound or outbound shipment

This method schedules an inbound or outbound shipment for a user with shipments ordering permission.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.shipmentsv2
from equinix.services.shipmentsv2.models.shipment_create import ShipmentCreate
from equinix.services.shipmentsv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.shipmentsv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.shipmentsv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.shipmentsv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.shipmentsv2.ShipmentsApi(api_client)
    shipment_create = {"customerReferenceId":"Customer Reference information free text","description":"Please provide any additonal details the technician may need to complete your request.","details":{"carrier":"DHL","carrierTrackingNumbers":["DHL930182000"],"numberOfBoxes":1},"attachments":[{"id":"85d9660a-f877-405a-b38e-8e61a4f77f44","name":"additionalattachment.docx"}],"contacts":[{"type":"TECHNICAL","firstName":"John","lastName":"Doe","availability":"WORK_HOURS","timezone":"America/New_York","details":[{"value":"johndoe@acme.com","type":"EMAIL"},{"value":"+65-1111111","type":"PHONE"},{"value":"+65-1111111","type":"MOBILE"}]},{"registeredUsers":["john_doe"],"type":"NOTIFICATION"}]} # ShipmentCreate |  (optional)

    try:
        # Schedule inbound or outbound shipment
        api_instance.schedule_inbound_or_outbound_shipment(shipment_create=shipment_create)
    except Exception as e:
        print("Exception when calling ShipmentsApi->schedule_inbound_or_outbound_shipment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shipment_create** | [**ShipmentCreate**](ShipmentCreate.md)|  | [optional] 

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
**201** | Created |  * Location - Location of shipment request <br>  |
**400** | Bad Request |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_inbound_or_outbound_shipment**
> update_inbound_or_outbound_shipment(order_id, shipment_modify_request)

Update inbound or outbound shipment

This method modifies an inbound or outbound shipment for a user with shipments ordering permission.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.shipmentsv2
from equinix.services.shipmentsv2.models.shipment_modify_request import ShipmentModifyRequest
from equinix.services.shipmentsv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.shipmentsv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.shipmentsv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.shipmentsv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.shipmentsv2.ShipmentsApi(api_client)
    order_id = 'order_id_example' # str | Identifier of the shipments order
    shipment_modify_request = equinix.services.shipmentsv2.ShipmentModifyRequest() # ShipmentModifyRequest | The Shipment to be updated

    try:
        # Update inbound or outbound shipment
        api_instance.update_inbound_or_outbound_shipment(order_id, shipment_modify_request)
    except Exception as e:
        print("Exception when calling ShipmentsApi->update_inbound_or_outbound_shipment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**| Identifier of the shipments order | 
 **shipment_modify_request** | [**ShipmentModifyRequest**](ShipmentModifyRequest.md)| The Shipment to be updated | 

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
**202** | Accepted |  * Location - Location of shipment request <br>  |
**204** | No content |  * Location - Location of shipment request <br>  |
**400** | Bad Request |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

