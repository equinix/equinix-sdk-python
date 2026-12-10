# DedicatedPortDefaultConfigurationConnectionAsideAccessPointPortPhysicalPort


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**speed** | **int** | in Mbps | [optional] 
**interface** | [**DedicatedPortDefaultConfigurationConnectionAsideAccessPointPortPhysicalPortInterface**](DedicatedPortDefaultConfigurationConnectionAsideAccessPointPortPhysicalPortInterface.md) |  | [optional] 
**demarcation_point** | [**PortConfigurationConnectionAsideAccessPointPortPhysicalPortDemarcationPoint**](PortConfigurationConnectionAsideAccessPointPortPhysicalPortDemarcationPoint.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.dedicated_port_default_configuration_connection_aside_access_point_port_physical_port import DedicatedPortDefaultConfigurationConnectionAsideAccessPointPortPhysicalPort

# TODO update the JSON string below
json = "{}"
# create an instance of DedicatedPortDefaultConfigurationConnectionAsideAccessPointPortPhysicalPort from a JSON string
dedicated_port_default_configuration_connection_aside_access_point_port_physical_port_instance = DedicatedPortDefaultConfigurationConnectionAsideAccessPointPortPhysicalPort.from_json(json)
# print the JSON string representation of the object
print(DedicatedPortDefaultConfigurationConnectionAsideAccessPointPortPhysicalPort.to_json())

# convert the object into a dict
dedicated_port_default_configuration_connection_aside_access_point_port_physical_port_dict = dedicated_port_default_configuration_connection_aside_access_point_port_physical_port_instance.to_dict()
# create an instance of DedicatedPortDefaultConfigurationConnectionAsideAccessPointPortPhysicalPort from a dict
dedicated_port_default_configuration_connection_aside_access_point_port_physical_port_from_dict = DedicatedPortDefaultConfigurationConnectionAsideAccessPointPortPhysicalPort.from_dict(dedicated_port_default_configuration_connection_aside_access_point_port_physical_port_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


