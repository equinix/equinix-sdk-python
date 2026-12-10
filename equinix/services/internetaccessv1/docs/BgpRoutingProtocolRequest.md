# BgpRoutingProtocolRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer_asn_range** | [**BgpRoutingProtocolRequestAllOfCustomerAsnRange**](BgpRoutingProtocolRequestAllOfCustomerAsnRange.md) |  | [optional] 
**customer_asn** | **int** | Customer Autonomous System Number. The eligible ASN range is: 1 - 64495 or 65536 - 4199999999.  | [optional] 
**bgp_auth_key** | **str** | BGP authentication key  | [optional] 
**export_policy** | [**BgpRoutingProtocolRequestAllOfExportPolicy**](BgpRoutingProtocolRequestAllOfExportPolicy.md) |  | 
**ipv4** | [**RoutingProtocolIpv4Request**](RoutingProtocolIpv4Request.md) |  | [optional] 
**ipv6** | [**RoutingProtocolIpv6Request**](RoutingProtocolIpv6Request.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.bgp_routing_protocol_request import BgpRoutingProtocolRequest

# TODO update the JSON string below
json = "{}"
# create an instance of BgpRoutingProtocolRequest from a JSON string
bgp_routing_protocol_request_instance = BgpRoutingProtocolRequest.from_json(json)
# print the JSON string representation of the object
print(BgpRoutingProtocolRequest.to_json())

# convert the object into a dict
bgp_routing_protocol_request_dict = bgp_routing_protocol_request_instance.to_dict()
# create an instance of BgpRoutingProtocolRequest from a dict
bgp_routing_protocol_request_from_dict = BgpRoutingProtocolRequest.from_dict(bgp_routing_protocol_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


