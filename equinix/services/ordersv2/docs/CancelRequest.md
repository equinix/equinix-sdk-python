# CancelRequest

Cancelling the Order

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reason** | **str** | Reason for cancellation | 
**attachments** | [**List[Attachment]**](Attachment.md) | File(s) attached | [optional] 
**line_ids** | **List[str]** | Refers to the &#x60;lineId&#x60; of product/service. | [optional] 

## Example

```python
from equinix.services.ordersv2.models.cancel_request import CancelRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CancelRequest from a JSON string
cancel_request_instance = CancelRequest.from_json(json)
# print the JSON string representation of the object
print(CancelRequest.to_json())

# convert the object into a dict
cancel_request_dict = cancel_request_instance.to_dict()
# create an instance of CancelRequest from a dict
cancel_request_from_dict = CancelRequest.from_dict(cancel_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


