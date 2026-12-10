# UnauthorizedErrorInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**correlation_id** | **str** | Correlation ID to trace the error back | [optional] 
**error_message** | **str** | Error Message | 
**error_code** | **str** | Error Code | 
**details** | **str** | Error Details | [optional] 
**help** | **str** | URL to a help page for the corresponding errorCode | [optional] 
**additional_info** | [**List[ErrorAdditionalInfo]**](ErrorAdditionalInfo.md) | Additional information about the error | [optional] 

## Example

```python
from equinix.services.supportv2.models.unauthorized_error_inner import UnauthorizedErrorInner

# TODO update the JSON string below
json = "{}"
# create an instance of UnauthorizedErrorInner from a JSON string
unauthorized_error_inner_instance = UnauthorizedErrorInner.from_json(json)
# print the JSON string representation of the object
print(UnauthorizedErrorInner.to_json())

# convert the object into a dict
unauthorized_error_inner_dict = unauthorized_error_inner_instance.to_dict()
# create an instance of UnauthorizedErrorInner from a dict
unauthorized_error_inner_from_dict = UnauthorizedErrorInner.from_dict(unauthorized_error_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


