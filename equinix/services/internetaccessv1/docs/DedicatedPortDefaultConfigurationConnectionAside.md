# DedicatedPortDefaultConfigurationConnectionAside


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**access_point** | [**DedicatedPortDefaultConfigurationConnectionAsideAccessPoint**](DedicatedPortDefaultConfigurationConnectionAsideAccessPoint.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.dedicated_port_default_configuration_connection_aside import DedicatedPortDefaultConfigurationConnectionAside

# TODO update the JSON string below
json = "{}"
# create an instance of DedicatedPortDefaultConfigurationConnectionAside from a JSON string
dedicated_port_default_configuration_connection_aside_instance = DedicatedPortDefaultConfigurationConnectionAside.from_json(json)
# print the JSON string representation of the object
print(DedicatedPortDefaultConfigurationConnectionAside.to_json())

# convert the object into a dict
dedicated_port_default_configuration_connection_aside_dict = dedicated_port_default_configuration_connection_aside_instance.to_dict()
# create an instance of DedicatedPortDefaultConfigurationConnectionAside from a dict
dedicated_port_default_configuration_connection_aside_from_dict = DedicatedPortDefaultConfigurationConnectionAside.from_dict(dedicated_port_default_configuration_connection_aside_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


