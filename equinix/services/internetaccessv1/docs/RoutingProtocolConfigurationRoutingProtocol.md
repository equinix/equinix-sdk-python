# RoutingProtocolConfigurationRoutingProtocol


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**RoutingProtocolConfigurationRoutingProtocolType**](RoutingProtocolConfigurationRoutingProtocolType.md) |  | [optional] 
**ipv4** | [**RoutingProtocolConfigurationIp**](RoutingProtocolConfigurationIp.md) |  | [optional] 
**ipv6** | [**RoutingProtocolConfigurationIp**](RoutingProtocolConfigurationIp.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.routing_protocol_configuration_routing_protocol import RoutingProtocolConfigurationRoutingProtocol

# TODO update the JSON string below
json = "{}"
# create an instance of RoutingProtocolConfigurationRoutingProtocol from a JSON string
routing_protocol_configuration_routing_protocol_instance = RoutingProtocolConfigurationRoutingProtocol.from_json(json)
# print the JSON string representation of the object
print(RoutingProtocolConfigurationRoutingProtocol.to_json())

# convert the object into a dict
routing_protocol_configuration_routing_protocol_dict = routing_protocol_configuration_routing_protocol_instance.to_dict()
# create an instance of RoutingProtocolConfigurationRoutingProtocol from a dict
routing_protocol_configuration_routing_protocol_from_dict = RoutingProtocolConfigurationRoutingProtocol.from_dict(routing_protocol_configuration_routing_protocol_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


