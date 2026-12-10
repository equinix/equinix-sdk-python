# OutboundServiceDetailShipmentDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**outbound_type** | [**OutboundServiceDetailShipmentDetailsOutboundType**](OutboundServiceDetailShipmentDetailsOutboundType.md) |  | 
**carrier_name** | [**OutboundServiceDetailShipmentDetailsCarrierName**](OutboundServiceDetailShipmentDetailsCarrierName.md) |  | [optional] 
**tracking_number** | **str** |  | [optional] 
**no_of_boxes** | **int** |  | [optional] 
**declared_value** | **str** |  | [optional] 
**label_exists** | **bool** |  | [optional] 
**ship_to_address** | [**OutboundServiceDetailShipmentDetailsShipToAddress**](OutboundServiceDetailShipmentDetailsShipToAddress.md) |  | [optional] 
**other_carrier_name** | **str** |  | [optional] 
**uploaded_label** | [**Attachment**](Attachment.md) |  | [optional] 
**insure_shipment** | **bool** |  | [optional] 
**pick_up_from_cage_suite** | **bool** |  | [optional] 
**description** | **str** |  | [optional] 

## Example

```python
from equinix.services.shipmentsv1.models.outbound_service_detail_shipment_details import OutboundServiceDetailShipmentDetails

# TODO update the JSON string below
json = "{}"
# create an instance of OutboundServiceDetailShipmentDetails from a JSON string
outbound_service_detail_shipment_details_instance = OutboundServiceDetailShipmentDetails.from_json(json)
# print the JSON string representation of the object
print(OutboundServiceDetailShipmentDetails.to_json())

# convert the object into a dict
outbound_service_detail_shipment_details_dict = outbound_service_detail_shipment_details_instance.to_dict()
# create an instance of OutboundServiceDetailShipmentDetails from a dict
outbound_service_detail_shipment_details_from_dict = OutboundServiceDetailShipmentDetails.from_dict(outbound_service_detail_shipment_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


