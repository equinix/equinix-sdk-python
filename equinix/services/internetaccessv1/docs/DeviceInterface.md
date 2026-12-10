# DeviceInterface


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**type** | [**DeviceInterfaceType**](DeviceInterfaceType.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.device_interface import DeviceInterface

# TODO update the JSON string below
json = "{}"
# create an instance of DeviceInterface from a JSON string
device_interface_instance = DeviceInterface.from_json(json)
# print the JSON string representation of the object
print(DeviceInterface.to_json())

# convert the object into a dict
device_interface_dict = device_interface_instance.to_dict()
# create an instance of DeviceInterface from a dict
device_interface_from_dict = DeviceInterface.from_dict(device_interface_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


