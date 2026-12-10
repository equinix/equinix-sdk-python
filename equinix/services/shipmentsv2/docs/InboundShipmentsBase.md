# InboundShipmentsBase


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**carrier_name** | **str** | This field should be used to specify carrier name when &#x60;carrier&#x60; is of &#x60;OTHER&#x60; | [optional] 
**number_of_boxes** | **float** | Number of boxes to be received. | [optional] 

## Example

```python
from equinix.services.shipmentsv2.models.inbound_shipments_base import InboundShipmentsBase

# TODO update the JSON string below
json = "{}"
# create an instance of InboundShipmentsBase from a JSON string
inbound_shipments_base_instance = InboundShipmentsBase.from_json(json)
# print the JSON string representation of the object
print(InboundShipmentsBase.to_json())

# convert the object into a dict
inbound_shipments_base_dict = inbound_shipments_base_instance.to_dict()
# create an instance of InboundShipmentsBase from a dict
inbound_shipments_base_from_dict = InboundShipmentsBase.from_dict(inbound_shipments_base_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


