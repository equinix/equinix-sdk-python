# VirtualConnectionDefaultConfigurationConnectionAside


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**access_point** | [**VirtualConnectionDefaultConfigurationConnectionAsideAccessPoint**](VirtualConnectionDefaultConfigurationConnectionAsideAccessPoint.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.virtual_connection_default_configuration_connection_aside import VirtualConnectionDefaultConfigurationConnectionAside

# TODO update the JSON string below
json = "{}"
# create an instance of VirtualConnectionDefaultConfigurationConnectionAside from a JSON string
virtual_connection_default_configuration_connection_aside_instance = VirtualConnectionDefaultConfigurationConnectionAside.from_json(json)
# print the JSON string representation of the object
print(VirtualConnectionDefaultConfigurationConnectionAside.to_json())

# convert the object into a dict
virtual_connection_default_configuration_connection_aside_dict = virtual_connection_default_configuration_connection_aside_instance.to_dict()
# create an instance of VirtualConnectionDefaultConfigurationConnectionAside from a dict
virtual_connection_default_configuration_connection_aside_from_dict = VirtualConnectionDefaultConfigurationConnectionAside.from_dict(virtual_connection_default_configuration_connection_aside_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


