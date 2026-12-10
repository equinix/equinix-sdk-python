# CancelCase


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reason** | **str** | Enter any cancellation details. | 

## Example

```python
from equinix.services.supportv2.models.cancel_case import CancelCase

# TODO update the JSON string below
json = "{}"
# create an instance of CancelCase from a JSON string
cancel_case_instance = CancelCase.from_json(json)
# print the JSON string representation of the object
print(CancelCase.to_json())

# convert the object into a dict
cancel_case_dict = cancel_case_instance.to_dict()
# create an instance of CancelCase from a dict
cancel_case_from_dict = CancelCase.from_dict(cancel_case_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


