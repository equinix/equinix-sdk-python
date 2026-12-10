# VirtualConnectionDefaultConfigurationRoutingProtocol


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**ProductCatalogRoutingProtocolType**](ProductCatalogRoutingProtocolType.md) |  | 
**ipv4** | [**VirtualConnectionDefaultConfigurationRoutingProtocolIp**](VirtualConnectionDefaultConfigurationRoutingProtocolIp.md) |  | 
**ipv6** | [**VirtualConnectionDefaultConfigurationRoutingProtocolIp**](VirtualConnectionDefaultConfigurationRoutingProtocolIp.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.virtual_connection_default_configuration_routing_protocol import VirtualConnectionDefaultConfigurationRoutingProtocol

# TODO update the JSON string below
json = "{}"
# create an instance of VirtualConnectionDefaultConfigurationRoutingProtocol from a JSON string
virtual_connection_default_configuration_routing_protocol_instance = VirtualConnectionDefaultConfigurationRoutingProtocol.from_json(json)
# print the JSON string representation of the object
print(VirtualConnectionDefaultConfigurationRoutingProtocol.to_json())

# convert the object into a dict
virtual_connection_default_configuration_routing_protocol_dict = virtual_connection_default_configuration_routing_protocol_instance.to_dict()
# create an instance of VirtualConnectionDefaultConfigurationRoutingProtocol from a dict
virtual_connection_default_configuration_routing_protocol_from_dict = VirtualConnectionDefaultConfigurationRoutingProtocol.from_dict(virtual_connection_default_configuration_routing_protocol_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


