# ModifyCaseResponseResult

Result of the modification request.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**case_id** | **str** |  | [optional] 
**case_notes_id** | **str** |  | [optional] 
**case_number** | **str** | Case number. | [optional] 

## Example

```python
from equinix.services.supportv2.models.modify_case_response_result import ModifyCaseResponseResult

# TODO update the JSON string below
json = "{}"
# create an instance of ModifyCaseResponseResult from a JSON string
modify_case_response_result_instance = ModifyCaseResponseResult.from_json(json)
# print the JSON string representation of the object
print(ModifyCaseResponseResult.to_json())

# convert the object into a dict
modify_case_response_result_dict = modify_case_response_result_instance.to_dict()
# create an instance of ModifyCaseResponseResult from a dict
modify_case_response_result_from_dict = ModifyCaseResponseResult.from_dict(modify_case_response_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


