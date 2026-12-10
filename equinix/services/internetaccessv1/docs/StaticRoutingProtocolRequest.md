# StaticRoutingProtocolRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ipv4** | [**RoutingProtocolIpv4Request**](RoutingProtocolIpv4Request.md) |  | [optional] 
**ipv6** | [**RoutingProtocolIpv6Request**](RoutingProtocolIpv6Request.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.static_routing_protocol_request import StaticRoutingProtocolRequest

# TODO update the JSON string below
json = "{}"
# create an instance of StaticRoutingProtocolRequest from a JSON string
static_routing_protocol_request_instance = StaticRoutingProtocolRequest.from_json(json)
# print the JSON string representation of the object
print(StaticRoutingProtocolRequest.to_json())

# convert the object into a dict
static_routing_protocol_request_dict = static_routing_protocol_request_instance.to_dict()
# create an instance of StaticRoutingProtocolRequest from a dict
static_routing_protocol_request_from_dict = StaticRoutingProtocolRequest.from_dict(static_routing_protocol_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


