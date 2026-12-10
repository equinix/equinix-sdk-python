# DedicatedPortDefaultConfigurationRoutingProtocolIp


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer_route** | [**DedicatedPortDefaultConfigurationRoutingProtocolIpCustomerRoute**](DedicatedPortDefaultConfigurationRoutingProtocolIpCustomerRoute.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.dedicated_port_default_configuration_routing_protocol_ip import DedicatedPortDefaultConfigurationRoutingProtocolIp

# TODO update the JSON string below
json = "{}"
# create an instance of DedicatedPortDefaultConfigurationRoutingProtocolIp from a JSON string
dedicated_port_default_configuration_routing_protocol_ip_instance = DedicatedPortDefaultConfigurationRoutingProtocolIp.from_json(json)
# print the JSON string representation of the object
print(DedicatedPortDefaultConfigurationRoutingProtocolIp.to_json())

# convert the object into a dict
dedicated_port_default_configuration_routing_protocol_ip_dict = dedicated_port_default_configuration_routing_protocol_ip_instance.to_dict()
# create an instance of DedicatedPortDefaultConfigurationRoutingProtocolIp from a dict
dedicated_port_default_configuration_routing_protocol_ip_from_dict = DedicatedPortDefaultConfigurationRoutingProtocolIp.from_dict(dedicated_port_default_configuration_routing_protocol_ip_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


