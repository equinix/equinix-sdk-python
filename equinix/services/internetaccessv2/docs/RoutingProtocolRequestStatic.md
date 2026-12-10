# RoutingProtocolRequestStatic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tags** | **List[str]** |  | [optional] 
**type** | **str** |  | [default to 'STATIC']
**name** | **str** | Name of the routing protocol instance.  | [optional] 
**description** | **str** | Description of the routing protocol instance  | [optional] 
**ipv4** | [**RoutingProtocolIpv4Request**](RoutingProtocolIpv4Request.md) |  | [optional] 
**ipv6** | [**RoutingProtocolIpv6Request**](RoutingProtocolIpv6Request.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv2.models.routing_protocol_request_static import RoutingProtocolRequestStatic

# TODO update the JSON string below
json = "{}"
# create an instance of RoutingProtocolRequestStatic from a JSON string
routing_protocol_request_static_instance = RoutingProtocolRequestStatic.from_json(json)
# print the JSON string representation of the object
print(RoutingProtocolRequestStatic.to_json())

# convert the object into a dict
routing_protocol_request_static_dict = routing_protocol_request_static_instance.to_dict()
# create an instance of RoutingProtocolRequestStatic from a dict
routing_protocol_request_static_from_dict = RoutingProtocolRequestStatic.from_dict(routing_protocol_request_static_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


