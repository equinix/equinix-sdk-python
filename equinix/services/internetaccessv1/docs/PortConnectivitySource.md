# PortConnectivitySource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**PortConnectivitySourceType**](PortConnectivitySourceType.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.port_connectivity_source import PortConnectivitySource

# TODO update the JSON string below
json = "{}"
# create an instance of PortConnectivitySource from a JSON string
port_connectivity_source_instance = PortConnectivitySource.from_json(json)
# print the JSON string representation of the object
print(PortConnectivitySource.to_json())

# convert the object into a dict
port_connectivity_source_dict = port_connectivity_source_instance.to_dict()
# create an instance of PortConnectivitySource from a dict
port_connectivity_source_from_dict = PortConnectivitySource.from_dict(port_connectivity_source_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


