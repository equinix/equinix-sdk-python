# RoutingProtocolPeeringConnectionItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | **str** | Ip block URI | 
**uuid** | **UUID** |  | 
**type** | [**ConnectionType**](ConnectionType.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.routing_protocol_peering_connection_item import RoutingProtocolPeeringConnectionItem

# TODO update the JSON string below
json = "{}"
# create an instance of RoutingProtocolPeeringConnectionItem from a JSON string
routing_protocol_peering_connection_item_instance = RoutingProtocolPeeringConnectionItem.from_json(json)
# print the JSON string representation of the object
print(RoutingProtocolPeeringConnectionItem.to_json())

# convert the object into a dict
routing_protocol_peering_connection_item_dict = routing_protocol_peering_connection_item_instance.to_dict()
# create an instance of RoutingProtocolPeeringConnectionItem from a dict
routing_protocol_peering_connection_item_from_dict = RoutingProtocolPeeringConnectionItem.from_dict(routing_protocol_peering_connection_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


