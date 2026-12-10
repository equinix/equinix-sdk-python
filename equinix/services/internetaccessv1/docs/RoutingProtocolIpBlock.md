# RoutingProtocolIpBlock


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer_route** | [**CustomerRoute**](CustomerRoute.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.routing_protocol_ip_block import RoutingProtocolIpBlock

# TODO update the JSON string below
json = "{}"
# create an instance of RoutingProtocolIpBlock from a JSON string
routing_protocol_ip_block_instance = RoutingProtocolIpBlock.from_json(json)
# print the JSON string representation of the object
print(RoutingProtocolIpBlock.to_json())

# convert the object into a dict
routing_protocol_ip_block_dict = routing_protocol_ip_block_instance.to_dict()
# create an instance of RoutingProtocolIpBlock from a dict
routing_protocol_ip_block_from_dict = RoutingProtocolIpBlock.from_dict(routing_protocol_ip_block_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


