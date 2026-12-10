# OutboundShipmentsBase


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**carrier_tracking_numbers** | **List[str]** | Shipment tracking number. This field is optional when carrier is of &#x60;CUSTOMER_CARRIER&#x60; | [optional] 
**carrier_name** | **str** | This field should be used to specify carrier name when &#x60;carrier&#x60; is of &#x60;OTHER&#x60;. | [optional] 
**number_of_boxes** | **float** | Number of boxes to be sent. This field is optional when carrier is of &#x60;CUSTOMER_CARRIER&#x60;  | [optional] 
**declared_value** | **float** | Declared value of outbound shipment in dollars. This field is optional when carrier is of &#x60;CUSTOMER_CARRIER&#x60; | [optional] 

## Example

```python
from equinix.services.shipmentsv2.models.outbound_shipments_base import OutboundShipmentsBase

# TODO update the JSON string below
json = "{}"
# create an instance of OutboundShipmentsBase from a JSON string
outbound_shipments_base_instance = OutboundShipmentsBase.from_json(json)
# print the JSON string representation of the object
print(OutboundShipmentsBase.to_json())

# convert the object into a dict
outbound_shipments_base_dict = outbound_shipments_base_instance.to_dict()
# create an instance of OutboundShipmentsBase from a dict
outbound_shipments_base_from_dict = OutboundShipmentsBase.from_dict(outbound_shipments_base_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


