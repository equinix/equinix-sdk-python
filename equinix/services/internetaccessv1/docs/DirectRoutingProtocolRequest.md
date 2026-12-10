# DirectRoutingProtocolRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ipv4** | [**DirectRoutingProtocolIpv4Request**](DirectRoutingProtocolIpv4Request.md) |  | [optional] 
**ipv6** | [**DirectRoutingProtocolIpv6Request**](DirectRoutingProtocolIpv6Request.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.direct_routing_protocol_request import DirectRoutingProtocolRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DirectRoutingProtocolRequest from a JSON string
direct_routing_protocol_request_instance = DirectRoutingProtocolRequest.from_json(json)
# print the JSON string representation of the object
print(DirectRoutingProtocolRequest.to_json())

# convert the object into a dict
direct_routing_protocol_request_dict = direct_routing_protocol_request_instance.to_dict()
# create an instance of DirectRoutingProtocolRequest from a dict
direct_routing_protocol_request_from_dict = DirectRoutingProtocolRequest.from_dict(direct_routing_protocol_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


