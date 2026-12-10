# ConnectorType


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**required_ports** | **int** |  | 
**optional_ports** | **int** |  | 
**locations** | [**List[ConnectorTypeLocation]**](ConnectorTypeLocation.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.connector_type import ConnectorType

# TODO update the JSON string below
json = "{}"
# create an instance of ConnectorType from a JSON string
connector_type_instance = ConnectorType.from_json(json)
# print the JSON string representation of the object
print(ConnectorType.to_json())

# convert the object into a dict
connector_type_dict = connector_type_instance.to_dict()
# create an instance of ConnectorType from a dict
connector_type_from_dict = ConnectorType.from_dict(connector_type_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


