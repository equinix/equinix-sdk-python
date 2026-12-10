# PortConfigurationConnectionAsideAccessPointPort


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**location** | [**PortConfigurationConnectionAsideAccessPointPortLocation**](PortConfigurationConnectionAsideAccessPointPortLocation.md) |  | 
**physical_port** | [**PortConfigurationConnectionAsideAccessPointPortPhysicalPort**](PortConfigurationConnectionAsideAccessPointPortPhysicalPort.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.port_configuration_connection_aside_access_point_port import PortConfigurationConnectionAsideAccessPointPort

# TODO update the JSON string below
json = "{}"
# create an instance of PortConfigurationConnectionAsideAccessPointPort from a JSON string
port_configuration_connection_aside_access_point_port_instance = PortConfigurationConnectionAsideAccessPointPort.from_json(json)
# print the JSON string representation of the object
print(PortConfigurationConnectionAsideAccessPointPort.to_json())

# convert the object into a dict
port_configuration_connection_aside_access_point_port_dict = port_configuration_connection_aside_access_point_port_instance.to_dict()
# create an instance of PortConfigurationConnectionAsideAccessPointPort from a dict
port_configuration_connection_aside_access_point_port_from_dict = PortConfigurationConnectionAsideAccessPointPort.from_dict(port_configuration_connection_aside_access_point_port_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


