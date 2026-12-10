# Error

Error with details

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error_code** | **str** | Error code in equinix standard | 
**error_message** | **str** | Error message | 
**details** | **str** | LOA not found | [optional] 
**correlation_id** | **str** | 8f1dh8123d | [optional] 
**help** | **str** | URL to a help page for the corresponding errorCode | [optional] 
**additional_info** | [**List[AdditionalInfo]**](AdditionalInfo.md) | List of additional information regarding the error | [optional] 

## Example

```python
from equinix.services.diloav1.models.error import Error

# TODO update the JSON string below
json = "{}"
# create an instance of Error from a JSON string
error_instance = Error.from_json(json)
# print the JSON string representation of the object
print(Error.to_json())

# convert the object into a dict
error_dict = error_instance.to_dict()
# create an instance of Error from a dict
error_from_dict = Error.from_dict(error_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


