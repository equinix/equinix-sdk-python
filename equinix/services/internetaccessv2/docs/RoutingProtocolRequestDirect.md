# RoutingProtocolRequestDirect


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tags** | **List[str]** |  | [optional] 
**type** | **str** |  | [default to 'DIRECT']
**name** | **str** | Name of the routing protocol instance.  | [optional] 
**description** | **str** | Description of the routing protocol instance  | [optional] 
**ipv4** | [**DirectRoutingProtocolIpv4Request**](DirectRoutingProtocolIpv4Request.md) |  | [optional] 
**ipv6** | [**DirectRoutingProtocolIpv6Request**](DirectRoutingProtocolIpv6Request.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv2.models.routing_protocol_request_direct import RoutingProtocolRequestDirect

# TODO update the JSON string below
json = "{}"
# create an instance of RoutingProtocolRequestDirect from a JSON string
routing_protocol_request_direct_instance = RoutingProtocolRequestDirect.from_json(json)
# print the JSON string representation of the object
print(RoutingProtocolRequestDirect.to_json())

# convert the object into a dict
routing_protocol_request_direct_dict = routing_protocol_request_direct_instance.to_dict()
# create an instance of RoutingProtocolRequestDirect from a dict
routing_protocol_request_direct_from_dict = RoutingProtocolRequestDirect.from_dict(routing_protocol_request_direct_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


