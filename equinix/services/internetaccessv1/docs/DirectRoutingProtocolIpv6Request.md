# DirectRoutingProtocolIpv6Request


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer_routes** | [**List[CustomerRouteIpv6Request]**](CustomerRouteIpv6Request.md) | Collection of customer routes of IP Version 6 (IPv6)  | 
**peerings** | [**List[DirectPeeringIpv6Request]**](DirectPeeringIpv6Request.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.direct_routing_protocol_ipv6_request import DirectRoutingProtocolIpv6Request

# TODO update the JSON string below
json = "{}"
# create an instance of DirectRoutingProtocolIpv6Request from a JSON string
direct_routing_protocol_ipv6_request_instance = DirectRoutingProtocolIpv6Request.from_json(json)
# print the JSON string representation of the object
print(DirectRoutingProtocolIpv6Request.to_json())

# convert the object into a dict
direct_routing_protocol_ipv6_request_dict = direct_routing_protocol_ipv6_request_instance.to_dict()
# create an instance of DirectRoutingProtocolIpv6Request from a dict
direct_routing_protocol_ipv6_request_from_dict = DirectRoutingProtocolIpv6Request.from_dict(direct_routing_protocol_ipv6_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


