# NegotiationsRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reference_id** | **str** | Unique identifier to reference specific activity or order line id.  | 
**action** | [**NegotiationsRequestAction**](NegotiationsRequestAction.md) |  | 
**reason** | **str** | Reason for cancelling the negotiation | [optional] 

## Example

```python
from equinix.services.ordersv2.models.negotiations_request import NegotiationsRequest

# TODO update the JSON string below
json = "{}"
# create an instance of NegotiationsRequest from a JSON string
negotiations_request_instance = NegotiationsRequest.from_json(json)
# print the JSON string representation of the object
print(NegotiationsRequest.to_json())

# convert the object into a dict
negotiations_request_dict = negotiations_request_instance.to_dict()
# create an instance of NegotiationsRequest from a dict
negotiations_request_from_dict = NegotiationsRequest.from_dict(negotiations_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


