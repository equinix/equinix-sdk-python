# RoutingProtocolRequestBase


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tags** | **List[str]** |  | [optional] 
**type** | **str** | Allowed values: - BGP - DIRECT - STATIC  | 
**name** | **str** | Name of the routing protocol instance.  | [optional] 
**description** | **str** | Description of the routing protocol instance  | [optional] 

## Example

```python
from equinix.services.internetaccessv2.models.routing_protocol_request_base import RoutingProtocolRequestBase

# TODO update the JSON string below
json = "{}"
# create an instance of RoutingProtocolRequestBase from a JSON string
routing_protocol_request_base_instance = RoutingProtocolRequestBase.from_json(json)
# print the JSON string representation of the object
print(RoutingProtocolRequestBase.to_json())

# convert the object into a dict
routing_protocol_request_base_dict = routing_protocol_request_base_instance.to_dict()
# create an instance of RoutingProtocolRequestBase from a dict
routing_protocol_request_base_from_dict = RoutingProtocolRequestBase.from_dict(routing_protocol_request_base_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


