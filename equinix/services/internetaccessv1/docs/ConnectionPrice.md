# ConnectionPrice


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **UUID** | Unique identifier assigned to the connection. Either the uuid or the remaining attributes must be supplied. | [optional] 
**type** | [**ConnectionType**](ConnectionType.md) |  | 
**a_side** | [**ASidePrice**](ASidePrice.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.connection_price import ConnectionPrice

# TODO update the JSON string below
json = "{}"
# create an instance of ConnectionPrice from a JSON string
connection_price_instance = ConnectionPrice.from_json(json)
# print the JSON string representation of the object
print(ConnectionPrice.to_json())

# convert the object into a dict
connection_price_dict = connection_price_instance.to_dict()
# create an instance of ConnectionPrice from a dict
connection_price_from_dict = ConnectionPrice.from_dict(connection_price_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


