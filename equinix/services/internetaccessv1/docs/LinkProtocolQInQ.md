# LinkProtocolQInQ


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**vlan_c_tag** | **int** | vlan client tag | 
**vlan_s_tag** | **int** | vlan service tag | 

## Example

```python
from equinix.services.internetaccessv1.models.link_protocol_qin_q import LinkProtocolQInQ

# TODO update the JSON string below
json = "{}"
# create an instance of LinkProtocolQInQ from a JSON string
link_protocol_qin_q_instance = LinkProtocolQInQ.from_json(json)
# print the JSON string representation of the object
print(LinkProtocolQInQ.to_json())

# convert the object into a dict
link_protocol_qin_q_dict = link_protocol_qin_q_instance.to_dict()
# create an instance of LinkProtocolQInQ from a dict
link_protocol_qin_q_from_dict = LinkProtocolQInQ.from_dict(link_protocol_qin_q_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


