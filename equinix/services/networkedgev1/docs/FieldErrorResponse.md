# FieldErrorResponse

Detailed field error response object

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error_code** | **str** | Error code | 
**error_message** | **str** | Error message | 
**additional_info** | [**List[AdditionalInfo]**](AdditionalInfo.md) | More information about the error | [optional] 
**details** | **str** | The property that caused the error | [optional] 
**help** | **str** | help String | [optional] 
**correlation_id** | **str** | correlationId | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.field_error_response import FieldErrorResponse

# TODO update the JSON string below
json = "{}"
# create an instance of FieldErrorResponse from a JSON string
field_error_response_instance = FieldErrorResponse.from_json(json)
# print the JSON string representation of the object
print(FieldErrorResponse.to_json())

# convert the object into a dict
field_error_response_dict = field_error_response_instance.to_dict()
# create an instance of FieldErrorResponse from a dict
field_error_response_from_dict = FieldErrorResponse.from_dict(field_error_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


