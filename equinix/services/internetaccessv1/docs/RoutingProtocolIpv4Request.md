# RoutingProtocolIpv4Request


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer_routes** | [**List[CustomerRouteIpv4Request]**](CustomerRouteIpv4Request.md) | Collection of customer routes of IP Version 4 (IPv4)  | 

## Example

```python
from equinix.services.internetaccessv1.models.routing_protocol_ipv4_request import RoutingProtocolIpv4Request

# TODO update the JSON string below
json = "{}"
# create an instance of RoutingProtocolIpv4Request from a JSON string
routing_protocol_ipv4_request_instance = RoutingProtocolIpv4Request.from_json(json)
# print the JSON string representation of the object
print(RoutingProtocolIpv4Request.to_json())

# convert the object into a dict
routing_protocol_ipv4_request_dict = routing_protocol_ipv4_request_instance.to_dict()
# create an instance of RoutingProtocolIpv4Request from a dict
routing_protocol_ipv4_request_from_dict = RoutingProtocolIpv4Request.from_dict(routing_protocol_ipv4_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


