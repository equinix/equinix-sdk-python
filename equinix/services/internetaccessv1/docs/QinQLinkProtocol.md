# QinQLinkProtocol


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**vlan_c_tag** | **int** | VLAN C-Tag number for QINQ link protocol type  | 
**vlan_s_tag** | **int** | VLAN S-Tag number for QINQ link protocol type  | 

## Example

```python
from equinix.services.internetaccessv1.models.qin_q_link_protocol import QinQLinkProtocol

# TODO update the JSON string below
json = "{}"
# create an instance of QinQLinkProtocol from a JSON string
qin_q_link_protocol_instance = QinQLinkProtocol.from_json(json)
# print the JSON string representation of the object
print(QinQLinkProtocol.to_json())

# convert the object into a dict
qin_q_link_protocol_dict = qin_q_link_protocol_instance.to_dict()
# create an instance of QinQLinkProtocol from a dict
qin_q_link_protocol_from_dict = QinQLinkProtocol.from_dict(qin_q_link_protocol_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


