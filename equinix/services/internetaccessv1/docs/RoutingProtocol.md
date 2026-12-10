# RoutingProtocol


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**RoutingProtocolType**](RoutingProtocolType.md) |  | 
**ipv4** | [**RoutingProtocolIpBlock**](RoutingProtocolIpBlock.md) |  | [optional] 
**ipv6** | [**RoutingProtocolIpBlock**](RoutingProtocolIpBlock.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.routing_protocol import RoutingProtocol

# TODO update the JSON string below
json = "{}"
# create an instance of RoutingProtocol from a JSON string
routing_protocol_instance = RoutingProtocol.from_json(json)
# print the JSON string representation of the object
print(RoutingProtocol.to_json())

# convert the object into a dict
routing_protocol_dict = routing_protocol_instance.to_dict()
# create an instance of RoutingProtocol from a dict
routing_protocol_from_dict = RoutingProtocol.from_dict(routing_protocol_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


