# InboundRules


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**protocol** | **str** | Protocol. | [optional] 
**src_port** | **str** | Source port. | [optional] 
**dst_port** | **str** | Destination port. | [optional] 
**subnet** | **str** | An array of subnets. | [optional] 
**seq_no** | **int** | The sequence number of the inbound rule. | [optional] 
**description** | **str** | Description of the inboundRule. | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.inbound_rules import InboundRules

# TODO update the JSON string below
json = "{}"
# create an instance of InboundRules from a JSON string
inbound_rules_instance = InboundRules.from_json(json)
# print the JSON string representation of the object
print(InboundRules.to_json())

# convert the object into a dict
inbound_rules_dict = inbound_rules_instance.to_dict()
# create an instance of InboundRules from a dict
inbound_rules_from_dict = InboundRules.from_dict(inbound_rules_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


