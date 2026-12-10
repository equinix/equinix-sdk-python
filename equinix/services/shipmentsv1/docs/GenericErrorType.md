# GenericErrorType


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** |  | 
**message** | **str** |  | 

## Example

```python
from equinix.services.shipmentsv1.models.generic_error_type import GenericErrorType

# TODO update the JSON string below
json = "{}"
# create an instance of GenericErrorType from a JSON string
generic_error_type_instance = GenericErrorType.from_json(json)
# print the JSON string representation of the object
print(GenericErrorType.to_json())

# convert the object into a dict
generic_error_type_dict = generic_error_type_instance.to_dict()
# create an instance of GenericErrorType from a dict
generic_error_type_from_dict = GenericErrorType.from_dict(generic_error_type_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


