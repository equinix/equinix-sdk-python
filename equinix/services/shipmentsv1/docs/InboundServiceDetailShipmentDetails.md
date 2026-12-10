# InboundServiceDetailShipmentDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**no_of_boxes** | **int** | No of boxes | 
**is_over_sized** | **bool** | if Box is oversized | [optional] 
**description** | **str** | description of inbound shipment | [optional] 
**tracking_number** | **List[str]** | Tracking number | [optional] 
**inbound_type** | [**InboundServiceDetailShipmentDetailsInboundType**](InboundServiceDetailShipmentDetailsInboundType.md) |  | 
**carrier_name** | [**InboundServiceDetailShipmentDetailsCarrierName**](InboundServiceDetailShipmentDetailsCarrierName.md) |  | [optional] 
**other_carrier_name** | **str** | Other Carrier Name | [optional] 

## Example

```python
from equinix.services.shipmentsv1.models.inbound_service_detail_shipment_details import InboundServiceDetailShipmentDetails

# TODO update the JSON string below
json = "{}"
# create an instance of InboundServiceDetailShipmentDetails from a JSON string
inbound_service_detail_shipment_details_instance = InboundServiceDetailShipmentDetails.from_json(json)
# print the JSON string representation of the object
print(InboundServiceDetailShipmentDetails.to_json())

# convert the object into a dict
inbound_service_detail_shipment_details_dict = inbound_service_detail_shipment_details_instance.to_dict()
# create an instance of InboundServiceDetailShipmentDetails from a dict
inbound_service_detail_shipment_details_from_dict = InboundServiceDetailShipmentDetails.from_dict(inbound_service_detail_shipment_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


