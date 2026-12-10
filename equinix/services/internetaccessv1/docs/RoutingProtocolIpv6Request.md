# RoutingProtocolIpv6Request


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer_routes** | [**List[CustomerRouteIpv6Request]**](CustomerRouteIpv6Request.md) | Collection of customer routes of IP Version 6 (IPv6)  | 

## Example

```python
from equinix.services.internetaccessv1.models.routing_protocol_ipv6_request import RoutingProtocolIpv6Request

# TODO update the JSON string below
json = "{}"
# create an instance of RoutingProtocolIpv6Request from a JSON string
routing_protocol_ipv6_request_instance = RoutingProtocolIpv6Request.from_json(json)
# print the JSON string representation of the object
print(RoutingProtocolIpv6Request.to_json())

# convert the object into a dict
routing_protocol_ipv6_request_dict = routing_protocol_ipv6_request_instance.to_dict()
# create an instance of RoutingProtocolIpv6Request from a dict
routing_protocol_ipv6_request_from_dict = RoutingProtocolIpv6Request.from_dict(routing_protocol_ipv6_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


