# LinkProtocol


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**LinkProtocolType**](LinkProtocolType.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.link_protocol import LinkProtocol

# TODO update the JSON string below
json = "{}"
# create an instance of LinkProtocol from a JSON string
link_protocol_instance = LinkProtocol.from_json(json)
# print the JSON string representation of the object
print(LinkProtocol.to_json())

# convert the object into a dict
link_protocol_dict = link_protocol_instance.to_dict()
# create an instance of LinkProtocol from a dict
link_protocol_from_dict = LinkProtocol.from_dict(link_protocol_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


