# DedicatedPortDefaultConfigurationRoutingProtocol


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**DedicatedPortDefaultConfigurationRoutingProtocolType**](DedicatedPortDefaultConfigurationRoutingProtocolType.md) |  | [optional] 
**ipv4** | [**DedicatedPortDefaultConfigurationRoutingProtocolIp**](DedicatedPortDefaultConfigurationRoutingProtocolIp.md) |  | [optional] 
**ipv6** | [**DedicatedPortDefaultConfigurationRoutingProtocolIp**](DedicatedPortDefaultConfigurationRoutingProtocolIp.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.dedicated_port_default_configuration_routing_protocol import DedicatedPortDefaultConfigurationRoutingProtocol

# TODO update the JSON string below
json = "{}"
# create an instance of DedicatedPortDefaultConfigurationRoutingProtocol from a JSON string
dedicated_port_default_configuration_routing_protocol_instance = DedicatedPortDefaultConfigurationRoutingProtocol.from_json(json)
# print the JSON string representation of the object
print(DedicatedPortDefaultConfigurationRoutingProtocol.to_json())

# convert the object into a dict
dedicated_port_default_configuration_routing_protocol_dict = dedicated_port_default_configuration_routing_protocol_instance.to_dict()
# create an instance of DedicatedPortDefaultConfigurationRoutingProtocol from a dict
dedicated_port_default_configuration_routing_protocol_from_dict = DedicatedPortDefaultConfigurationRoutingProtocol.from_dict(dedicated_port_default_configuration_routing_protocol_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


