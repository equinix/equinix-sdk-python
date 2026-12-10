# ValidationErrorAdditionalInfo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_property** | **str** | Property at which the validation violation occurs. Can be empty when validation happens at the object top level. | [optional] 
**reason** | **str** | Fallback error message in plain English. | 
**validation_rule_tag** | **str** | Violated validation rule tag. | 
**validation_root** | **str** | Name of the object at which the validation violation occurs. Can be empty when validation happens inline at the request params. | [optional] 
**validation_parameters** | **Dict[str, str]** | A map containing additional violation parameters, these can be used to render localized error messages. The list of available parameters is different for each validationRuleTag. | [optional] 

## Example

```python
from equinix.services.securecabinetv1.models.validation_error_additional_info import ValidationErrorAdditionalInfo

# TODO update the JSON string below
json = "{}"
# create an instance of ValidationErrorAdditionalInfo from a JSON string
validation_error_additional_info_instance = ValidationErrorAdditionalInfo.from_json(json)
# print the JSON string representation of the object
print(ValidationErrorAdditionalInfo.to_json())

# convert the object into a dict
validation_error_additional_info_dict = validation_error_additional_info_instance.to_dict()
# create an instance of ValidationErrorAdditionalInfo from a dict
validation_error_additional_info_from_dict = ValidationErrorAdditionalInfo.from_dict(validation_error_additional_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


