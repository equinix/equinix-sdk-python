# ClientErrorType


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** |  | 
**message** | **str** |  | 

## Example

```python
from equinix.services.shipmentsv1.models.client_error_type import ClientErrorType

# TODO update the JSON string below
json = "{}"
# create an instance of ClientErrorType from a JSON string
client_error_type_instance = ClientErrorType.from_json(json)
# print the JSON string representation of the object
print(ClientErrorType.to_json())

# convert the object into a dict
client_error_type_dict = client_error_type_instance.to_dict()
# create an instance of ClientErrorType from a dict
client_error_type_from_dict = ClientErrorType.from_dict(client_error_type_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


