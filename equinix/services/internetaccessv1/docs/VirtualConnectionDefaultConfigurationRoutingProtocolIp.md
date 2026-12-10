# VirtualConnectionDefaultConfigurationRoutingProtocolIp


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer_route** | [**VirtualConnectionDefaultConfigurationRoutingProtocolIpCustomerRoute**](VirtualConnectionDefaultConfigurationRoutingProtocolIpCustomerRoute.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.virtual_connection_default_configuration_routing_protocol_ip import VirtualConnectionDefaultConfigurationRoutingProtocolIp

# TODO update the JSON string below
json = "{}"
# create an instance of VirtualConnectionDefaultConfigurationRoutingProtocolIp from a JSON string
virtual_connection_default_configuration_routing_protocol_ip_instance = VirtualConnectionDefaultConfigurationRoutingProtocolIp.from_json(json)
# print the JSON string representation of the object
print(VirtualConnectionDefaultConfigurationRoutingProtocolIp.to_json())

# convert the object into a dict
virtual_connection_default_configuration_routing_protocol_ip_dict = virtual_connection_default_configuration_routing_protocol_ip_instance.to_dict()
# create an instance of VirtualConnectionDefaultConfigurationRoutingProtocolIp from a dict
virtual_connection_default_configuration_routing_protocol_ip_from_dict = VirtualConnectionDefaultConfigurationRoutingProtocolIp.from_dict(virtual_connection_default_configuration_routing_protocol_ip_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


