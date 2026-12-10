# ConnectionService


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**media_types** | [**List[MediaType]**](MediaType.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.connection_service import ConnectionService

# TODO update the JSON string below
json = "{}"
# create an instance of ConnectionService from a JSON string
connection_service_instance = ConnectionService.from_json(json)
# print the JSON string representation of the object
print(ConnectionService.to_json())

# convert the object into a dict
connection_service_dict = connection_service_instance.to_dict()
# create an instance of ConnectionService from a dict
connection_service_from_dict = ConnectionService.from_dict(connection_service_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


