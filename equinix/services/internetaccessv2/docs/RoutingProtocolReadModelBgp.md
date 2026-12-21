# RoutingProtocolReadModelBgp


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tags** | **List[str]** |  | [optional] 
**href** | **str** | Routing protocol URI | [optional] 
**uuid** | **UUID** | Routing protocol identifier | [optional] 
**type** | **str** |  | [default to 'BGP']
**name** | **str** | Name of the routing protocol instance. | 
**description** | **str** | Description of the routing protocol instance | [optional] 
**ipv4** | [**RoutingProtocolIpv4**](RoutingProtocolIpv4.md) |  | [optional] 
**ipv6** | [**RoutingProtocolIpv6**](RoutingProtocolIpv6.md) |  | [optional] 
**change_log** | [**ChangeLog**](ChangeLog.md) |  | [optional] 
**customer_asn** | **int** | Autonomous System Number | 
**customer_asn_range** | [**AsnRange**](AsnRange.md) |  | [optional] 
**equinix_asn** | **int** | Autonomous System Number | 
**bgp_authentication_type** | [**BgpAuthenticationType**](BgpAuthenticationType.md) |  | [optional] 
**export_policy** | [**ExportPolicy**](ExportPolicy.md) |  | 

## Example

```python
from equinix.services.internetaccessv2.models.routing_protocol_read_model_bgp import RoutingProtocolReadModelBgp

# TODO update the JSON string below
json = "{}"
# create an instance of RoutingProtocolReadModelBgp from a JSON string
routing_protocol_read_model_bgp_instance = RoutingProtocolReadModelBgp.from_json(json)
# print the JSON string representation of the object
print(RoutingProtocolReadModelBgp.to_json())

# convert the object into a dict
routing_protocol_read_model_bgp_dict = routing_protocol_read_model_bgp_instance.to_dict()
# create an instance of RoutingProtocolReadModelBgp from a dict
routing_protocol_read_model_bgp_from_dict = RoutingProtocolReadModelBgp.from_dict(routing_protocol_read_model_bgp_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


