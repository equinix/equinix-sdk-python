# CancelCaseResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**CancelCaseResponseStatus**](CancelCaseResponseStatus.md) |  | 

## Example

```python
from equinix.services.supportv2.models.cancel_case_response import CancelCaseResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CancelCaseResponse from a JSON string
cancel_case_response_instance = CancelCaseResponse.from_json(json)
# print the JSON string representation of the object
print(CancelCaseResponse.to_json())

# convert the object into a dict
cancel_case_response_dict = cancel_case_response_instance.to_dict()
# create an instance of CancelCaseResponse from a dict
cancel_case_response_from_dict = CancelCaseResponse.from_dict(cancel_case_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


