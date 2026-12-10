# DirectRoutingProtocolIpv4Request


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer_routes** | [**List[CustomerRouteIpv4Request]**](CustomerRouteIpv4Request.md) | Collection of customer routes of IP Version 4 (IPv4)  | 
**peerings** | [**List[DirectPeeringIpv4Request]**](DirectPeeringIpv4Request.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.direct_routing_protocol_ipv4_request import DirectRoutingProtocolIpv4Request

# TODO update the JSON string below
json = "{}"
# create an instance of DirectRoutingProtocolIpv4Request from a JSON string
direct_routing_protocol_ipv4_request_instance = DirectRoutingProtocolIpv4Request.from_json(json)
# print the JSON string representation of the object
print(DirectRoutingProtocolIpv4Request.to_json())

# convert the object into a dict
direct_routing_protocol_ipv4_request_dict = direct_routing_protocol_ipv4_request_instance.to_dict()
# create an instance of DirectRoutingProtocolIpv4Request from a dict
direct_routing_protocol_ipv4_request_from_dict = DirectRoutingProtocolIpv4Request.from_dict(direct_routing_protocol_ipv4_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


