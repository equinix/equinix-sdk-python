# ServerErrorType


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** |  | 
**message** | **str** |  | 

## Example

```python
from equinix.services.shipmentsv1.models.server_error_type import ServerErrorType

# TODO update the JSON string below
json = "{}"
# create an instance of ServerErrorType from a JSON string
server_error_type_instance = ServerErrorType.from_json(json)
# print the JSON string representation of the object
print(ServerErrorType.to_json())

# convert the object into a dict
server_error_type_dict = server_error_type_instance.to_dict()
# create an instance of ServerErrorType from a dict
server_error_type_from_dict = ServerErrorType.from_dict(server_error_type_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


