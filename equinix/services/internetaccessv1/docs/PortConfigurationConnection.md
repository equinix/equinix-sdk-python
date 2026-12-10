# PortConfigurationConnection


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**aside** | [**PortConfigurationConnectionAside**](PortConfigurationConnectionAside.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.port_configuration_connection import PortConfigurationConnection

# TODO update the JSON string below
json = "{}"
# create an instance of PortConfigurationConnection from a JSON string
port_configuration_connection_instance = PortConfigurationConnection.from_json(json)
# print the JSON string representation of the object
print(PortConfigurationConnection.to_json())

# convert the object into a dict
port_configuration_connection_dict = port_configuration_connection_instance.to_dict()
# create an instance of PortConfigurationConnection from a dict
port_configuration_connection_from_dict = PortConfigurationConnection.from_dict(port_configuration_connection_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


