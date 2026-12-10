# PendingStorageRequestShipmentDetailsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**storage_id** | **str** |  | 
**cage** | **str** |  | 
**account_number** | **str** |  | 
**deliver_to_cage** | **bool** |  | 
**additional_details** | **str** | Scope of work | [optional] 
**customer_reference_number** | **object** | You may use numbers and text in this field to enter reference information for your records. This will also appear in your reports and details. You may use this information to search for this content on the submitted requests page. | [optional] 
**purchase_information** | **str** | Purchase Order Number | [optional] 

## Example

```python
from equinix.services.shipmentsv1.models.pending_storage_request_shipment_details_inner import PendingStorageRequestShipmentDetailsInner

# TODO update the JSON string below
json = "{}"
# create an instance of PendingStorageRequestShipmentDetailsInner from a JSON string
pending_storage_request_shipment_details_inner_instance = PendingStorageRequestShipmentDetailsInner.from_json(json)
# print the JSON string representation of the object
print(PendingStorageRequestShipmentDetailsInner.to_json())

# convert the object into a dict
pending_storage_request_shipment_details_inner_dict = pending_storage_request_shipment_details_inner_instance.to_dict()
# create an instance of PendingStorageRequestShipmentDetailsInner from a dict
pending_storage_request_shipment_details_inner_from_dict = PendingStorageRequestShipmentDetailsInner.from_dict(pending_storage_request_shipment_details_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


