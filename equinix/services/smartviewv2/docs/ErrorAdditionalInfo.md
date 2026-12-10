# ErrorAdditionalInfo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**constraint_code** | **str** | Violated constraint name (simple class name). Can be used to render and localize the validation message by the consumer component such as a frontend application. | [optional] 
**root** | **str** | The root bean. Multiple parameters can be validated during a single validation call, this parameter indicates the validated parameter name (example pagination, requestBody etc.). | [optional] 
**var_property** | **str** | Represents the JSON path of the property that failed validation. Can be used to map the failed property to the UI input. | [optional] 
**reason** | **str** | Server side constraint violation message. Can be used as a translation fallback. The message will always be in English. | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.error_additional_info import ErrorAdditionalInfo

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


