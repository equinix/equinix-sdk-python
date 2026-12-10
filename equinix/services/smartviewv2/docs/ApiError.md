# ApiError


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error_code** | **str** | Application error code. | 
**error_message** | **str** | Application error message | 
**correlation_id** | **str** | Correlation ID without any sensitive or meaningful information. | [optional] 
**details** | **str** | More information on errors. | [optional] 
**help** | **str** | URL to a help page for the corresponding errorCode.  | [optional] 
**additional_info** | [**List[ErrorAdditionalInfo]**](ErrorAdditionalInfo.md) | Contains application specific information for this error. The object inside this array can have any number of application specific properties. It has two reserved properties (they are optional): - property - This refers to the name of one of the following that is passed when invoking the API - query parameter, path parameter, JSON property of HTTP request body. It is used if there is a need to explicitly hightlight the name of the property. - reason - Error message specific to the corresponding property.  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.api_error import ApiError

# TODO update the JSON string below
json = "{}"
# create an instance of ApiError from a JSON string
api_error_instance = ApiError.from_json(json)
# print the JSON string representation of the object
print(ApiError.to_json())

# convert the object into a dict
api_error_dict = api_error_instance.to_dict()
# create an instance of ApiError from a dict
api_error_from_dict = ApiError.from_dict(api_error_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


