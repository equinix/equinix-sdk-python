# PortConfigurationConnectionAside


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**access_point** | [**PortConfigurationConnectionAsideAccessPoint**](PortConfigurationConnectionAsideAccessPoint.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.port_configuration_connection_aside import PortConfigurationConnectionAside

# TODO update the JSON string below
json = "{}"
# create an instance of PortConfigurationConnectionAside from a JSON string
port_configuration_connection_aside_instance = PortConfigurationConnectionAside.from_json(json)
# print the JSON string representation of the object
print(PortConfigurationConnectionAside.to_json())

# convert the object into a dict
port_configuration_connection_aside_dict = port_configuration_connection_aside_instance.to_dict()
# create an instance of PortConfigurationConnectionAside from a dict
port_configuration_connection_aside_from_dict = PortConfigurationConnectionAside.from_dict(port_configuration_connection_aside_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


