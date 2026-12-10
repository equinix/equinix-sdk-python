# InboundShipmentsUpdate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**carrier_name** | **str** | This field should be used to specify carrier name when &#x60;carrier&#x60; is of &#x60;OTHER&#x60; | [optional] 
**number_of_boxes** | **float** | Number of boxes to be received. | [optional] 
**carrier** | [**InboundShipmentsUpdateAllOfCarrier**](InboundShipmentsUpdateAllOfCarrier.md) |  | [optional] 
**carrier_tracking_numbers** | **List[str]** | Shipment tracking number. | [optional] 
**cage_delivery** | **bool** | When set to &#x60;true&#x60;, shipment will be delivered to cage. | [optional] 

## Example

```python
from equinix.services.shipmentsv2.models.inbound_shipments_update import InboundShipmentsUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of InboundShipmentsUpdate from a JSON string
inbound_shipments_update_instance = InboundShipmentsUpdate.from_json(json)
# print the JSON string representation of the object
print(InboundShipmentsUpdate.to_json())

# convert the object into a dict
inbound_shipments_update_dict = inbound_shipments_update_instance.to_dict()
# create an instance of InboundShipmentsUpdate from a dict
inbound_shipments_update_from_dict = InboundShipmentsUpdate.from_dict(inbound_shipments_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


