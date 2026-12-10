# ErrorAdditionalInfo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_property** | **str** | Property at which the error occurs. Can be empty. | [optional] 
**reason** | **str** | Fallback error message in plain English. | [optional] 

## Example

```python
from equinix.services.securecabinetv1.models.error_additional_info import ErrorAdditionalInfo

# TODO update the JSON string below
json = "{}"
# create an instance of ErrorAdditionalInfo from a JSON string
error_additional_info_instance = ErrorAdditionalInfo.from_json(json)
# print the JSON string representation of the object
print(ErrorAdditionalInfo.to_json())

# convert the object into a dict
error_additional_info_dict = error_additional_info_instance.to_dict()
# create an instance of ErrorAdditionalInfo from a dict
error_additional_info_from_dict = ErrorAdditionalInfo.from_dict(error_additional_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


