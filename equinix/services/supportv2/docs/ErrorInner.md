# ErrorInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error_code** | **str** | Error Code | 
**error_message** | **str** | Error Message | 
**details** | **str** | Error Details | [optional] 
**correlation_id** | **str** | Correlation ID to trace the error back | [optional] 
**help** | **str** | URL to a help page for the corresponding errorCode | [optional] 
**additional_info** | [**List[ErrorAdditionalInfo]**](ErrorAdditionalInfo.md) | Additional information about the error | [optional] 

## Example

```python
from equinix.services.supportv2.models.error_inner import ErrorInner

# TODO update the JSON string below
json = "{}"
# create an instance of ErrorInner from a JSON string
error_inner_instance = ErrorInner.from_json(json)
# print the JSON string representation of the object
print(ErrorInner.to_json())

# convert the object into a dict
error_inner_dict = error_inner_instance.to_dict()
# create an instance of ErrorInner from a dict
error_inner_from_dict = ErrorInner.from_dict(error_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


