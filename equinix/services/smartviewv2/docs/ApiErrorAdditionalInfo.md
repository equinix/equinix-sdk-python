# ApiErrorAdditionalInfo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**constraint_code** | **str** |  | [optional] 
**reason** | **str** |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.api_error_additional_info import ApiErrorAdditionalInfo

# TODO update the JSON string below
json = "{}"
# create an instance of ApiErrorAdditionalInfo from a JSON string
api_error_additional_info_instance = ApiErrorAdditionalInfo.from_json(json)
# print the JSON string representation of the object
print(ApiErrorAdditionalInfo.to_json())

# convert the object into a dict
api_error_additional_info_dict = api_error_additional_info_instance.to_dict()
# create an instance of ApiErrorAdditionalInfo from a dict
api_error_additional_info_from_dict = ApiErrorAdditionalInfo.from_dict(api_error_additional_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


