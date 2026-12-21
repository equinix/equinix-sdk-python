# RoutingProtocolReadModelBase


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tags** | **List[str]** |  | [optional] 
**href** | **str** | Routing protocol URI | [optional] 
**uuid** | **UUID** | Routing protocol identifier | [optional] 
**type** | **str** | Allowed values: - BGP - DIRECT - STATIC  | 
**name** | **str** | Name of the routing protocol instance. | 
**description** | **str** | Description of the routing protocol instance | [optional] 
**ipv4** | [**RoutingProtocolIpv4**](RoutingProtocolIpv4.md) |  | [optional] 
**ipv6** | [**RoutingProtocolIpv6**](RoutingProtocolIpv6.md) |  | [optional] 
**change_log** | [**ChangeLog**](ChangeLog.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv2.models.routing_protocol_read_model_base import RoutingProtocolReadModelBase

# TODO update the JSON string below
json = "{}"
# create an instance of RoutingProtocolReadModelBase from a JSON string
routing_protocol_read_model_base_instance = RoutingProtocolReadModelBase.from_json(json)
# print the JSON string representation of the object
print(RoutingProtocolReadModelBase.to_json())

# convert the object into a dict
routing_protocol_read_model_base_dict = routing_protocol_read_model_base_instance.to_dict()
# create an instance of RoutingProtocolReadModelBase from a dict
routing_protocol_read_model_base_from_dict = RoutingProtocolReadModelBase.from_dict(routing_protocol_read_model_base_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


