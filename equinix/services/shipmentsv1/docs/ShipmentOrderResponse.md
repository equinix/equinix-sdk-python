# ShipmentOrderResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**order_reference_id** | **str** | Order Reference Id | [optional] 
**order_number** | **str** | Order Number | 
**id** | **str** | Order Id | [optional] 
**sr_number** | **str** | SR Number | [optional] 

## Example

```python
from equinix.services.shipmentsv1.models.shipment_order_response import ShipmentOrderResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ShipmentOrderResponse from a JSON string
shipment_order_response_instance = ShipmentOrderResponse.from_json(json)
# print the JSON string representation of the object
print(ShipmentOrderResponse.to_json())

# convert the object into a dict
shipment_order_response_dict = shipment_order_response_instance.to_dict()
# create an instance of ShipmentOrderResponse from a dict
shipment_order_response_from_dict = ShipmentOrderResponse.from_dict(shipment_order_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


