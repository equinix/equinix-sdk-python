# DedicatedBandwidthConfigurationConnectionAsideAccessPointPort


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**physical_ports_quantity** | **int** |  | [optional] 
**physical_port** | [**DedicatedBandwidthConfigurationConnectionAsideAccessPointPortPhysicalPort**](DedicatedBandwidthConfigurationConnectionAsideAccessPointPortPhysicalPort.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.dedicated_bandwidth_configuration_connection_aside_access_point_port import DedicatedBandwidthConfigurationConnectionAsideAccessPointPort

# TODO update the JSON string below
json = "{}"
# create an instance of DedicatedBandwidthConfigurationConnectionAsideAccessPointPort from a JSON string
dedicated_bandwidth_configuration_connection_aside_access_point_port_instance = DedicatedBandwidthConfigurationConnectionAsideAccessPointPort.from_json(json)
# print the JSON string representation of the object
print(DedicatedBandwidthConfigurationConnectionAsideAccessPointPort.to_json())

# convert the object into a dict
dedicated_bandwidth_configuration_connection_aside_access_point_port_dict = dedicated_bandwidth_configuration_connection_aside_access_point_port_instance.to_dict()
# create an instance of DedicatedBandwidthConfigurationConnectionAsideAccessPointPort from a dict
dedicated_bandwidth_configuration_connection_aside_access_point_port_from_dict = DedicatedBandwidthConfigurationConnectionAsideAccessPointPort.from_dict(dedicated_bandwidth_configuration_connection_aside_access_point_port_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


