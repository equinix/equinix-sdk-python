# OutboundShipmentRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**contacts** | [**List[ContactInfo]**](ContactInfo.md) |  | 
**customer_reference_number** | **object** | You may use numbers and text in this field to enter reference information for your records. This will also appear in your reports and details. You may use this information to search for this content on the submitted requests page. | [optional] 
**purchase_order** | [**PurchaseOrder**](PurchaseOrder.md) |  | [optional] 
**ibx_location** | [**IbxLocation**](IbxLocation.md) |  | 
**service_details** | [**OutboundServiceDetail**](OutboundServiceDetail.md) |  | 
**attachments** | [**List[Attachment]**](Attachment.md) | Attachments | [optional] 

## Example

```python
from equinix.services.shipmentsv1.models.outbound_shipment_request import OutboundShipmentRequest

# TODO update the JSON string below
json = "{}"
# create an instance of OutboundShipmentRequest from a JSON string
outbound_shipment_request_instance = OutboundShipmentRequest.from_json(json)
# print the JSON string representation of the object
print(OutboundShipmentRequest.to_json())

# convert the object into a dict
outbound_shipment_request_dict = outbound_shipment_request_instance.to_dict()
# create an instance of OutboundShipmentRequest from a dict
outbound_shipment_request_from_dict = OutboundShipmentRequest.from_dict(outbound_shipment_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


