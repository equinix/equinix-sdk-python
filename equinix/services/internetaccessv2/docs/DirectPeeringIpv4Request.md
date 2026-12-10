# DirectPeeringIpv4Request


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connection** | [**Connection**](Connection.md) |  | [optional] 
**equinix_peer_ips** | **List[str]** | Peering IP addresses in Version 4 (IPv4)  | [optional] 
**equinix_vrrpip** | **str** | Virtual router group IP addresses in Version 4 (IPv4)  | [optional] 

## Example

```python
from equinix.services.internetaccessv2.models.direct_peering_ipv4_request import DirectPeeringIpv4Request

# TODO update the JSON string below
json = "{}"
# create an instance of DirectPeeringIpv4Request from a JSON string
direct_peering_ipv4_request_instance = DirectPeeringIpv4Request.from_json(json)
# print the JSON string representation of the object
print(DirectPeeringIpv4Request.to_json())

# convert the object into a dict
direct_peering_ipv4_request_dict = direct_peering_ipv4_request_instance.to_dict()
# create an instance of DirectPeeringIpv4Request from a dict
direct_peering_ipv4_request_from_dict = DirectPeeringIpv4Request.from_dict(direct_peering_ipv4_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


