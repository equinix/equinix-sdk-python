# RoutingProtocolConfigurationIp


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer_route** | [**RoutingProtocolConfigurationIpCustomerRoute**](RoutingProtocolConfigurationIpCustomerRoute.md) |  | [optional] 
**peering** | [**RoutingProtocolConfigurationIpPeering**](RoutingProtocolConfigurationIpPeering.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.routing_protocol_configuration_ip import RoutingProtocolConfigurationIp

# TODO update the JSON string below
json = "{}"
# create an instance of RoutingProtocolConfigurationIp from a JSON string
routing_protocol_configuration_ip_instance = RoutingProtocolConfigurationIp.from_json(json)
# print the JSON string representation of the object
print(RoutingProtocolConfigurationIp.to_json())

# convert the object into a dict
routing_protocol_configuration_ip_dict = routing_protocol_configuration_ip_instance.to_dict()
# create an instance of RoutingProtocolConfigurationIp from a dict
routing_protocol_configuration_ip_from_dict = RoutingProtocolConfigurationIp.from_dict(routing_protocol_configuration_ip_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


