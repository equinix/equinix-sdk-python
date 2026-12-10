# PortConfigurationConnectionAsideAccessPointPortPhysicalPort


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**speed** | **int** | in Mbps | 
**interface** | [**PortConfigurationConnectionAsideAccessPointPortPhysicalPortInterface**](PortConfigurationConnectionAsideAccessPointPortPhysicalPortInterface.md) |  | 
**demarcation_point** | [**PortConfigurationConnectionAsideAccessPointPortPhysicalPortDemarcationPoint**](PortConfigurationConnectionAsideAccessPointPortPhysicalPortDemarcationPoint.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.port_configuration_connection_aside_access_point_port_physical_port import PortConfigurationConnectionAsideAccessPointPortPhysicalPort

# TODO update the JSON string below
json = "{}"
# create an instance of PortConfigurationConnectionAsideAccessPointPortPhysicalPort from a JSON string
port_configuration_connection_aside_access_point_port_physical_port_instance = PortConfigurationConnectionAsideAccessPointPortPhysicalPort.from_json(json)
# print the JSON string representation of the object
print(PortConfigurationConnectionAsideAccessPointPortPhysicalPort.to_json())

# convert the object into a dict
port_configuration_connection_aside_access_point_port_physical_port_dict = port_configuration_connection_aside_access_point_port_physical_port_instance.to_dict()
# create an instance of PortConfigurationConnectionAsideAccessPointPortPhysicalPort from a dict
port_configuration_connection_aside_access_point_port_physical_port_from_dict = PortConfigurationConnectionAsideAccessPointPortPhysicalPort.from_dict(port_configuration_connection_aside_access_point_port_physical_port_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


