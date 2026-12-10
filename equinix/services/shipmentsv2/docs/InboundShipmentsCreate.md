# InboundShipmentsCreate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**carrier** | [**InboundShipmentsAllOfCarrier**](InboundShipmentsAllOfCarrier.md) |  | 
**carrier_tracking_numbers** | **List[str]** | Shipment tracking number. This field is optional when carrier is of &#x60;CUSTOMER_CARRIER&#x60; | 
**carrier_name** | **str** | This field should be used to specify carrier name when &#x60;carrier&#x60; is of &#x60;OTHER&#x60; | [optional] 
**number_of_boxes** | **float** | Number of boxes to be received. | 
**cage_delivery** | **bool** | When set to &#x60;true&#x60;, shipment will be delivered to cage. | [optional] [default to False]

## Example

```python
from equinix.services.shipmentsv2.models.inbound_shipments_create import InboundShipmentsCreate

# TODO update the JSON string below
json = "{}"
# create an instance of InboundShipmentsCreate from a JSON string
inbound_shipments_create_instance = InboundShipmentsCreate.from_json(json)
# print the JSON string representation of the object
print(InboundShipmentsCreate.to_json())

# convert the object into a dict
inbound_shipments_create_dict = inbound_shipments_create_instance.to_dict()
# create an instance of InboundShipmentsCreate from a dict
inbound_shipments_create_from_dict = InboundShipmentsCreate.from_dict(inbound_shipments_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


