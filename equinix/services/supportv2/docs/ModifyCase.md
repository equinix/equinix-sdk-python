# ModifyCase


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**text** | **str** | Enter any modification details/additional notes to the technician. | 
**attachments** | [**List[Attachment]**](Attachment.md) | File(s) attached to the case. e.g. picture of broken device, scanning of a bill or charge, etc... | [optional] 

## Example

```python
from equinix.services.supportv2.models.modify_case import ModifyCase

# TODO update the JSON string below
json = "{}"
# create an instance of ModifyCase from a JSON string
modify_case_instance = ModifyCase.from_json(json)
# print the JSON string representation of the object
print(ModifyCase.to_json())

# convert the object into a dict
modify_case_dict = modify_case_instance.to_dict()
# create an instance of ModifyCase from a dict
modify_case_from_dict = ModifyCase.from_dict(modify_case_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


