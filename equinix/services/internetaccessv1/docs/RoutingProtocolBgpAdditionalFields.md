# RoutingProtocolBgpAdditionalFields

BGP routing protocol

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer_asn** | **int** | Customer Autonomous System Number  | 
**customer_asn_range** | [**BgpRoutingProtocolRequestAllOfCustomerAsnRange**](BgpRoutingProtocolRequestAllOfCustomerAsnRange.md) |  | [optional] 
**equinix_asn** | **int** | Equinix Autonomous System Number  | 
**bgp_auth_key** | **str** | BGP authentication key  | [optional] 
**export_policy** | [**ExportPolicy**](ExportPolicy.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.routing_protocol_bgp_additional_fields import RoutingProtocolBgpAdditionalFields

# TODO update the JSON string below
json = "{}"
# create an instance of RoutingProtocolBgpAdditionalFields from a JSON string
routing_protocol_bgp_additional_fields_instance = RoutingProtocolBgpAdditionalFields.from_json(json)
# print the JSON string representation of the object
print(RoutingProtocolBgpAdditionalFields.to_json())

# convert the object into a dict
routing_protocol_bgp_additional_fields_dict = routing_protocol_bgp_additional_fields_instance.to_dict()
# create an instance of RoutingProtocolBgpAdditionalFields from a dict
routing_protocol_bgp_additional_fields_from_dict = RoutingProtocolBgpAdditionalFields.from_dict(routing_protocol_bgp_additional_fields_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


