# VirtualConnectionDefaultConfigurationConnection


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**aside** | [**VirtualConnectionDefaultConfigurationConnectionAside**](VirtualConnectionDefaultConfigurationConnectionAside.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.virtual_connection_default_configuration_connection import VirtualConnectionDefaultConfigurationConnection

# TODO update the JSON string below
json = "{}"
# create an instance of VirtualConnectionDefaultConfigurationConnection from a JSON string
virtual_connection_default_configuration_connection_instance = VirtualConnectionDefaultConfigurationConnection.from_json(json)
# print the JSON string representation of the object
print(VirtualConnectionDefaultConfigurationConnection.to_json())

# convert the object into a dict
virtual_connection_default_configuration_connection_dict = virtual_connection_default_configuration_connection_instance.to_dict()
# create an instance of VirtualConnectionDefaultConfigurationConnection from a dict
virtual_connection_default_configuration_connection_from_dict = VirtualConnectionDefaultConfigurationConnection.from_dict(virtual_connection_default_configuration_connection_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


