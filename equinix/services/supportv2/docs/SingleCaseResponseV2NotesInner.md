# SingleCaseResponseV2NotesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Identifier of the note. | [optional] 
**created_date_time** | **datetime** | A datetime string with format YYYY-MM-DDTHH:mm:ss.sssZ. | [optional] 
**text** | **str** | The content of the note. | [optional] 
**type** | [**SingleCaseResponseV2NotesInnerType**](SingleCaseResponseV2NotesInnerType.md) |  | [optional] 

## Example

```python
from equinix.services.supportv2.models.single_case_response_v2_notes_inner import SingleCaseResponseV2NotesInner

# TODO update the JSON string below
json = "{}"
# create an instance of SingleCaseResponseV2NotesInner from a JSON string
single_case_response_v2_notes_inner_instance = SingleCaseResponseV2NotesInner.from_json(json)
# print the JSON string representation of the object
print(SingleCaseResponseV2NotesInner.to_json())

# convert the object into a dict
single_case_response_v2_notes_inner_dict = single_case_response_v2_notes_inner_instance.to_dict()
# create an instance of SingleCaseResponseV2NotesInner from a dict
single_case_response_v2_notes_inner_from_dict = SingleCaseResponseV2NotesInner.from_dict(single_case_response_v2_notes_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


