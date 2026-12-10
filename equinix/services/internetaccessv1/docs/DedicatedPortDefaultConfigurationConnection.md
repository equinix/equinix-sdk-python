# DedicatedPortDefaultConfigurationConnection


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**aside** | [**DedicatedPortDefaultConfigurationConnectionAside**](DedicatedPortDefaultConfigurationConnectionAside.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.dedicated_port_default_configuration_connection import DedicatedPortDefaultConfigurationConnection

# TODO update the JSON string below
json = "{}"
# create an instance of DedicatedPortDefaultConfigurationConnection from a JSON string
dedicated_port_default_configuration_connection_instance = DedicatedPortDefaultConfigurationConnection.from_json(json)
# print the JSON string representation of the object
print(DedicatedPortDefaultConfigurationConnection.to_json())

# convert the object into a dict
dedicated_port_default_configuration_connection_dict = dedicated_port_default_configuration_connection_instance.to_dict()
# create an instance of DedicatedPortDefaultConfigurationConnection from a dict
dedicated_port_default_configuration_connection_from_dict = DedicatedPortDefaultConfigurationConnection.from_dict(dedicated_port_default_configuration_connection_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


