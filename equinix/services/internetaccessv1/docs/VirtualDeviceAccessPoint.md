# VirtualDeviceAccessPoint


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**virtual_device** | [**VirtualDevice**](VirtualDevice.md) |  | 
**interface** | [**DeviceInterface**](DeviceInterface.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.virtual_device_access_point import VirtualDeviceAccessPoint

# TODO update the JSON string below
json = "{}"
# create an instance of VirtualDeviceAccessPoint from a JSON string
virtual_device_access_point_instance = VirtualDeviceAccessPoint.from_json(json)
# print the JSON string representation of the object
print(VirtualDeviceAccessPoint.to_json())

# convert the object into a dict
virtual_device_access_point_dict = virtual_device_access_point_instance.to_dict()
# create an instance of VirtualDeviceAccessPoint from a dict
virtual_device_access_point_from_dict = VirtualDeviceAccessPoint.from_dict(virtual_device_access_point_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


