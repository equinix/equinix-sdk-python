# VlanQinQTag


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**vlan_c_tag** | **int** | vlan client tag | 
**vlan_s_tag** | **int** | vlan service tag | 

## Example

```python
from equinix.services.internetaccessv1.models.vlan_qin_q_tag import VlanQinQTag

# TODO update the JSON string below
json = "{}"
# create an instance of VlanQinQTag from a JSON string
vlan_qin_q_tag_instance = VlanQinQTag.from_json(json)
# print the JSON string representation of the object
print(VlanQinQTag.to_json())

# convert the object into a dict
vlan_qin_q_tag_dict = vlan_qin_q_tag_instance.to_dict()
# create an instance of VlanQinQTag from a dict
vlan_qin_q_tag_from_dict = VlanQinQTag.from_dict(vlan_qin_q_tag_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


