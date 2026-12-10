# PortLinkProtocol

Linking protocol

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**PortLinkProtocolType**](PortLinkProtocolType.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.port_link_protocol import PortLinkProtocol

# TODO update the JSON string below
json = "{}"
# create an instance of PortLinkProtocol from a JSON string
port_link_protocol_instance = PortLinkProtocol.from_json(json)
# print the JSON string representation of the object
print(PortLinkProtocol.to_json())

# convert the object into a dict
port_link_protocol_dict = port_link_protocol_instance.to_dict()
# create an instance of PortLinkProtocol from a dict
port_link_protocol_from_dict = PortLinkProtocol.from_dict(port_link_protocol_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


