# ConnectionReadModel


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | **str** | Connection URI | [optional] 
**uuid** | **UUID** |  | [optional] 
**type** | [**ConnectionType**](ConnectionType.md) |  | 
**name** | **str** | Name of the connection | 
**description** | **str** | Description of the connection | [optional] 
**change_log** | [**ChangeLog**](ChangeLog.md) |  | 
**bandwidth** | **int** | Bandwidth of the Connection in Mbps | 
**redundancy** | [**Redundancy**](Redundancy.md) |  | [optional] 
**a_side** | [**ASide**](ASide.md) |  | 
**tags** | **List[str]** |  | [optional] 
**links** | [**List[Link]**](Link.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.connection_read_model import ConnectionReadModel

# TODO update the JSON string below
json = "{}"
# create an instance of ConnectionReadModel from a JSON string
connection_read_model_instance = ConnectionReadModel.from_json(json)
# print the JSON string representation of the object
print(ConnectionReadModel.to_json())

# convert the object into a dict
connection_read_model_dict = connection_read_model_instance.to_dict()
# create an instance of ConnectionReadModel from a dict
connection_read_model_from_dict = ConnectionReadModel.from_dict(connection_read_model_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


