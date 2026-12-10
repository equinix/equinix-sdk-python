# RoutingProtocolReadModelBgpAdditionalFields

BGP routing protocol

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer_asn** | **int** | Autonomous System Number | 
**customer_asn_range** | [**AsnRange**](AsnRange.md) |  | [optional] 
**equinix_asn** | **int** | Autonomous System Number | 
**bgp_authentication_type** | [**BgpAuthenticationType**](BgpAuthenticationType.md) |  | [optional] 
**export_policy** | [**ExportPolicy**](ExportPolicy.md) |  | 

## Example

```python
from equinix.services.internetaccessv2.models.routing_protocol_read_model_bgp_additional_fields import RoutingProtocolReadModelBgpAdditionalFields

# TODO update the JSON string below
json = "{}"
# create an instance of RoutingProtocolReadModelBgpAdditionalFields from a JSON string
routing_protocol_read_model_bgp_additional_fields_instance = RoutingProtocolReadModelBgpAdditionalFields.from_json(json)
# print the JSON string representation of the object
print(RoutingProtocolReadModelBgpAdditionalFields.to_json())

# convert the object into a dict
routing_protocol_read_model_bgp_additional_fields_dict = routing_protocol_read_model_bgp_additional_fields_instance.to_dict()
# create an instance of RoutingProtocolReadModelBgpAdditionalFields from a dict
routing_protocol_read_model_bgp_additional_fields_from_dict = RoutingProtocolReadModelBgpAdditionalFields.from_dict(routing_protocol_read_model_bgp_additional_fields_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


