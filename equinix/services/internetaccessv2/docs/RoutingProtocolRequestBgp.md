# RoutingProtocolRequestBgp


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tags** | **List[str]** |  | [optional] 
**type** | **str** |  | [default to 'BGP']
**name** | **str** | Name of the routing protocol instance.  | [optional] 
**description** | **str** | Description of the routing protocol instance  | [optional] 
**customer_asn_range** | [**AsnRange**](AsnRange.md) |  | [optional] 
**customer_asn** | **int** | Autonomous System Number | [optional] 
**bgp_auth_key** | **str** | BGP authentication key | [optional] 
**export_policy** | [**BgpExportPolicy**](BgpExportPolicy.md) |  | 
**ipv4** | [**RoutingProtocolIpv4Request**](RoutingProtocolIpv4Request.md) |  | [optional] 
**ipv6** | [**RoutingProtocolIpv6Request**](RoutingProtocolIpv6Request.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv2.models.routing_protocol_request_bgp import RoutingProtocolRequestBgp

# TODO update the JSON string below
json = "{}"
# create an instance of RoutingProtocolRequestBgp from a JSON string
routing_protocol_request_bgp_instance = RoutingProtocolRequestBgp.from_json(json)
# print the JSON string representation of the object
print(RoutingProtocolRequestBgp.to_json())

# convert the object into a dict
routing_protocol_request_bgp_dict = routing_protocol_request_bgp_instance.to_dict()
# create an instance of RoutingProtocolRequestBgp from a dict
routing_protocol_request_bgp_from_dict = RoutingProtocolRequestBgp.from_dict(routing_protocol_request_bgp_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


