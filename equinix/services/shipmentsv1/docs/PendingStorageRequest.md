# PendingStorageRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**shipment_details** | [**List[PendingStorageRequestShipmentDetailsInner]**](PendingStorageRequestShipmentDetailsInner.md) |  | 
**contacts** | [**List[ContactInfo]**](ContactInfo.md) |  | 

## Example

```python
from equinix.services.shipmentsv1.models.pending_storage_request import PendingStorageRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PendingStorageRequest from a JSON string
pending_storage_request_instance = PendingStorageRequest.from_json(json)
# print the JSON string representation of the object
print(PendingStorageRequest.to_json())

# convert the object into a dict
pending_storage_request_dict = pending_storage_request_instance.to_dict()
# create an instance of PendingStorageRequest from a dict
pending_storage_request_from_dict = PendingStorageRequest.from_dict(pending_storage_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


