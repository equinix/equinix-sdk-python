# Dot1QLinkProtocol


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**vlan_tag** | **int** | VLAN Tag number for DOT1Q link protocol type  | 

## Example

```python
from equinix.services.internetaccessv1.models.dot1_q_link_protocol import Dot1QLinkProtocol

# TODO update the JSON string below
json = "{}"
# create an instance of Dot1QLinkProtocol from a JSON string
dot1_q_link_protocol_instance = Dot1QLinkProtocol.from_json(json)
# print the JSON string representation of the object
print(Dot1QLinkProtocol.to_json())

# convert the object into a dict
dot1_q_link_protocol_dict = dot1_q_link_protocol_instance.to_dict()
# create an instance of Dot1QLinkProtocol from a dict
dot1_q_link_protocol_from_dict = Dot1QLinkProtocol.from_dict(dot1_q_link_protocol_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


