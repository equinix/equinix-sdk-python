# ValidationError

Error responses are included with 4xx and 5xx HTTP responses from the API service. Either \"error\" or \"errors\" will be set.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error_code** | **str** | Application error code. Format :EQ-&lt;error code&gt; | 
**error_message** | **str** | Application error message | 
**correlation_id** | **str** | Correlation ID without any sensitive or meaningful information. | [optional] 
**details** | **str** | More information on errors. | [optional] 
**help** | **str** | Help message or URL to a help page for the corresponding errorCode. | [optional] 
**additional_info** | [**List[ValidationErrorAdditionalInfo]**](ValidationErrorAdditionalInfo.md) | Contains application specific information for this error. The object inside this array can have any number of application specific properties. | [optional] 

## Example

```python
from equinix.services.securecabinetv1.models.validation_error import ValidationError

# TODO update the JSON string below
json = "{}"
# create an instance of ValidationError from a JSON string
validation_error_instance = ValidationError.from_json(json)
# print the JSON string representation of the object
print(ValidationError.to_json())

# convert the object into a dict
validation_error_dict = validation_error_instance.to_dict()
# create an instance of ValidationError from a dict
validation_error_from_dict = ValidationError.from_dict(validation_error_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


