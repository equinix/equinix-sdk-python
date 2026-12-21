# VirtualDeviceReadModel


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **UUID** | Virtual device identifier | 
**type** | [**VirtualDeviceReadModelType**](VirtualDeviceReadModelType.md) |  | [optional] 
**href** | **str** | Virtual device URI | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.virtual_device_read_model import VirtualDeviceReadModel

# TODO update the JSON string below
json = "{}"
# create an instance of VirtualDeviceReadModel from a JSON string
virtual_device_read_model_instance = VirtualDeviceReadModel.from_json(json)
# print the JSON string representation of the object
print(VirtualDeviceReadModel.to_json())

# convert the object into a dict
virtual_device_read_model_dict = virtual_device_read_model_instance.to_dict()
# create an instance of VirtualDeviceReadModel from a dict
virtual_device_read_model_from_dict = VirtualDeviceReadModel.from_dict(virtual_device_read_model_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


