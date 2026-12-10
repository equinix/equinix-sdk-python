# PortConfigurationRoutingProtocol


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ipv4** | [**PortConfigurationRoutingProtocolIp**](PortConfigurationRoutingProtocolIp.md) |  | [optional] 
**ipv6** | [**PortConfigurationRoutingProtocolIp**](PortConfigurationRoutingProtocolIp.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.port_configuration_routing_protocol import PortConfigurationRoutingProtocol

# TODO update the JSON string below
json = "{}"
# create an instance of PortConfigurationRoutingProtocol from a JSON string
port_configuration_routing_protocol_instance = PortConfigurationRoutingProtocol.from_json(json)
# print the JSON string representation of the object
print(PortConfigurationRoutingProtocol.to_json())

# convert the object into a dict
port_configuration_routing_protocol_dict = port_configuration_routing_protocol_instance.to_dict()
# create an instance of PortConfigurationRoutingProtocol from a dict
port_configuration_routing_protocol_from_dict = PortConfigurationRoutingProtocol.from_dict(port_configuration_routing_protocol_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


