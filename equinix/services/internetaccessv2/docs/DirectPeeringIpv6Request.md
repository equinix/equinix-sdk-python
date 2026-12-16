# DirectPeeringIpv6Request


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connection** | **UUID** |  | [optional] 
**equinix_peer_ips** | **List[str]** | Peering IP addresses in Version 6 (IPv6)  | [optional] 
**equinix_vrrpip** | **str** | Virtual router group IP addresses in Version 6 (IPv6)  | [optional] 

## Example

```python
from equinix.services.internetaccessv2.models.direct_peering_ipv6_request import DirectPeeringIpv6Request

# TODO update the JSON string below
json = "{}"
# create an instance of DirectPeeringIpv6Request from a JSON string
direct_peering_ipv6_request_instance = DirectPeeringIpv6Request.from_json(json)
# print the JSON string representation of the object
print(DirectPeeringIpv6Request.to_json())

# convert the object into a dict
direct_peering_ipv6_request_dict = direct_peering_ipv6_request_instance.to_dict()
# create an instance of DirectPeeringIpv6Request from a dict
direct_peering_ipv6_request_from_dict = DirectPeeringIpv6Request.from_dict(direct_peering_ipv6_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


