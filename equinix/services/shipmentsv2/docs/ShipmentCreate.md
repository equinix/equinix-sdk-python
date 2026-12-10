# ShipmentCreate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**ShipmentCreateType**](ShipmentCreateType.md) |  | 
**requested_date_time** | **datetime** | Date and time of shipment schedule  in UTC timezone in ISO 8601 format. | 
**cage_id** | **str** | ID of cage where shipment is to be delivered to or retrieve from. | 
**details** | [**ShipmentCreateDetails**](ShipmentCreateDetails.md) |  | 
**account_number** | **str** | Customer account number. This is required if cage is shared. | [optional] 
**description** | **str** | Any additional information that the technician may need to complete your request | [optional] 
**customer_reference_id** | **str** | Customer Reference Number / External Reference Number | [optional] 
**purchase_order** | [**PurchaseOrder**](PurchaseOrder.md) |  | [optional] 
**attachments** | [**List[Attachment]**](Attachment.md) | Additional attachments that is required to facilitate scheduled shipments such as instruction manual or photos. To learn about including attachments in your request, see POST Attachment API.  | [optional] 
**contacts** | [**List[ShipmentCreateContactsInner]**](ShipmentCreateContactsInner.md) | The ordering user is the default Technical and Notification contacts. If you would like to provide a different Technical contact and/or additional Notification contacts, provide the Techical contact and Notificition contact(s) details. There can only be 1 Technical contact (registered user or not), but there can be more than 1 Notification contacts (registered users). | [optional] 

## Example

```python
from equinix.services.shipmentsv2.models.shipment_create import ShipmentCreate

# TODO update the JSON string below
json = "{}"
# create an instance of ShipmentCreate from a JSON string
shipment_create_instance = ShipmentCreate.from_json(json)
# print the JSON string representation of the object
print(ShipmentCreate.to_json())

# convert the object into a dict
shipment_create_dict = shipment_create_instance.to_dict()
# create an instance of ShipmentCreate from a dict
shipment_create_from_dict = ShipmentCreate.from_dict(shipment_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


