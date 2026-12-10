# PendingStorageOrderResponseInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**order_reference_id** | **str** | Order Reference Id | [optional] 
**order_number** | **str** | Order Number | 
**id** | **str** | Order Id | [optional] 
**sr_number** | **str** | SR Number | [optional] 
**storage_id** | **str** |  | 
**ibx** | **str** |  | 
**cage** | **str** |  | 
**account_number** | **str** |  | 
**tracking_number** | **str** |  | 

## Example

```python
from equinix.services.shipmentsv1.models.pending_storage_order_response_inner import PendingStorageOrderResponseInner

# TODO update the JSON string below
json = "{}"
# create an instance of PendingStorageOrderResponseInner from a JSON string
pending_storage_order_response_inner_instance = PendingStorageOrderResponseInner.from_json(json)
# print the JSON string representation of the object
print(PendingStorageOrderResponseInner.to_json())

# convert the object into a dict
pending_storage_order_response_inner_dict = pending_storage_order_response_inner_instance.to_dict()
# create an instance of PendingStorageOrderResponseInner from a dict
pending_storage_order_response_inner_from_dict = PendingStorageOrderResponseInner.from_dict(pending_storage_order_response_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


