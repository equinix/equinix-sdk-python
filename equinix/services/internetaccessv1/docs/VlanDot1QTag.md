# VlanDot1QTag


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**vlan_tag** | **int** | vlan tag allocated for connection. | 

## Example

```python
from equinix.services.internetaccessv1.models.vlan_dot1_q_tag import VlanDot1QTag

# TODO update the JSON string below
json = "{}"
# create an instance of VlanDot1QTag from a JSON string
vlan_dot1_q_tag_instance = VlanDot1QTag.from_json(json)
# print the JSON string representation of the object
print(VlanDot1QTag.to_json())

# convert the object into a dict
vlan_dot1_q_tag_dict = vlan_dot1_q_tag_instance.to_dict()
# create an instance of VlanDot1QTag from a dict
vlan_dot1_q_tag_from_dict = VlanDot1QTag.from_dict(vlan_dot1_q_tag_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


