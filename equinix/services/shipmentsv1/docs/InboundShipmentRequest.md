# InboundShipmentRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**contacts** | [**List[ContactInfo]**](ContactInfo.md) | Use this array to pass ordering contact, notification contacts and technical contact. Only one ordering contact, technical contact is allowed. One or more notification contacts are allowed. Ordering and notification contacts are always registered customers with the customer portal. Only username and contactType are valid for ordering and notification contacts, all other attributes will be ignored. &lt;br&gt; &lt;br&gt; Technical contact is optional. workPhoneCountryCode, workPhone and workPhonePrefToCall attributes are mandatory for Technical Contact(when Provided).  &lt;br&gt;&lt;br&gt;  If notification contact is not available to pass, please use ordering contact as notification contact also. &lt;br&gt;  | 
**customer_reference_number** | **object** | You may use numbers and text in this field to enter reference information for your records. This will also appear in your reports and details. You may use this information to search for this content on the submitted requests page. | [optional] 
**purchase_order** | [**PurchaseOrder**](PurchaseOrder.md) |  | [optional] 
**ibx_location** | [**IbxLocation**](IbxLocation.md) |  | 
**attachments** | [**List[Attachment]**](Attachment.md) | Attachments | [optional] 
**service_details** | [**InboundServiceDetail**](InboundServiceDetail.md) |  | 

## Example

```python
from equinix.services.shipmentsv1.models.inbound_shipment_request import InboundShipmentRequest

# TODO update the JSON string below
json = "{}"
# create an instance of InboundShipmentRequest from a JSON string
inbound_shipment_request_instance = InboundShipmentRequest.from_json(json)
# print the JSON string representation of the object
print(InboundShipmentRequest.to_json())

# convert the object into a dict
inbound_shipment_request_dict = inbound_shipment_request_instance.to_dict()
# create an instance of InboundShipmentRequest from a dict
inbound_shipment_request_from_dict = InboundShipmentRequest.from_dict(inbound_shipment_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


