# ServiceNetworkInterface


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**if_index** | **int** |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.service_network_interface import ServiceNetworkInterface

# TODO update the JSON string below
json = "{}"
# create an instance of ServiceNetworkInterface from a JSON string
service_network_interface_instance = ServiceNetworkInterface.from_json(json)
# print the JSON string representation of the object
print(ServiceNetworkInterface.to_json())

# convert the object into a dict
service_network_interface_dict = service_network_interface_instance.to_dict()
# create an instance of ServiceNetworkInterface from a dict
service_network_interface_from_dict = ServiceNetworkInterface.from_dict(service_network_interface_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


