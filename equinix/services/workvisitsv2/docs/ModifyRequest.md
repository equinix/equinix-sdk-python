# ModifyRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**contacts** | [**List[ContactRequestRegisteredUserUpdate]**](ContactRequestRegisteredUserUpdate.md) |  | [optional] 
**details** | [**WorkvisitsAdditionalInfo**](WorkvisitsAdditionalInfo.md) |  | [optional] 

## Example

```python
from equinix.services.workvisitsv2.models.modify_request import ModifyRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ModifyRequest from a JSON string
modify_request_instance = ModifyRequest.from_json(json)
# print the JSON string representation of the object
print(ModifyRequest.to_json())

# convert the object into a dict
modify_request_dict = modify_request_instance.to_dict()
# create an instance of ModifyRequest from a dict
modify_request_from_dict = ModifyRequest.from_dict(modify_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


