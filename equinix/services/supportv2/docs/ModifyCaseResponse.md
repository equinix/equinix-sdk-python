# ModifyCaseResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**result** | [**ModifyCaseResponseResult**](ModifyCaseResponseResult.md) |  | 

## Example

```python
from equinix.services.supportv2.models.modify_case_response import ModifyCaseResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ModifyCaseResponse from a JSON string
modify_case_response_instance = ModifyCaseResponse.from_json(json)
# print the JSON string representation of the object
print(ModifyCaseResponse.to_json())

# convert the object into a dict
modify_case_response_dict = modify_case_response_instance.to_dict()
# create an instance of ModifyCaseResponse from a dict
modify_case_response_from_dict = ModifyCaseResponse.from_dict(modify_case_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


