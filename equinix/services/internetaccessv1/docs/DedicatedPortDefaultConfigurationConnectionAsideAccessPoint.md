# DedicatedPortDefaultConfigurationConnectionAsideAccessPoint


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**location** | [**DedicatedPortDefaultConfigurationConnectionAsideAccessPointLocation**](DedicatedPortDefaultConfigurationConnectionAsideAccessPointLocation.md) |  | [optional] 
**port** | [**DedicatedPortDefaultConfigurationConnectionAsideAccessPointPort**](DedicatedPortDefaultConfigurationConnectionAsideAccessPointPort.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.dedicated_port_default_configuration_connection_aside_access_point import DedicatedPortDefaultConfigurationConnectionAsideAccessPoint

# TODO update the JSON string below
json = "{}"
# create an instance of DedicatedPortDefaultConfigurationConnectionAsideAccessPoint from a JSON string
dedicated_port_default_configuration_connection_aside_access_point_instance = DedicatedPortDefaultConfigurationConnectionAsideAccessPoint.from_json(json)
# print the JSON string representation of the object
print(DedicatedPortDefaultConfigurationConnectionAsideAccessPoint.to_json())

# convert the object into a dict
dedicated_port_default_configuration_connection_aside_access_point_dict = dedicated_port_default_configuration_connection_aside_access_point_instance.to_dict()
# create an instance of DedicatedPortDefaultConfigurationConnectionAsideAccessPoint from a dict
dedicated_port_default_configuration_connection_aside_access_point_from_dict = DedicatedPortDefaultConfigurationConnectionAsideAccessPoint.from_dict(dedicated_port_default_configuration_connection_aside_access_point_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


