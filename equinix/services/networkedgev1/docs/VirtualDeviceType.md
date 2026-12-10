# VirtualDeviceType


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**device_type_code** | [**DeviceTypeCode**](DeviceTypeCode.md) |  | [optional] 
**name** | **str** | The name of the device. | [optional] 
**description** | **str** | The description of the device. | [optional] 
**vendor** | **str** | The vendor of the device. | [optional] 
**category** | [**VirtualDeviceTypeCategory**](VirtualDeviceTypeCategory.md) |  | [optional] 
**max_interface_count** | **int** | The maximum available number of interfaces. | [optional] 
**default_interface_count** | **int** | The default number of interfaces. | [optional] 
**cluster_max_interface_count** | **int** | The maximum number of available interfaces in case you are clustering. | [optional] 
**cluster_default_interface_count** | **int** | The default number of available interfaces in case you are clustering. | [optional] 
**available_metros** | [**List[Metro]**](Metro.md) | An array of metros where the device is available. | [optional] 
**software_packages** | [**List[SoftwarePackage]**](SoftwarePackage.md) | An array of available software packages | [optional] 
**device_management_types** | [**List[GetAllowedInterfacesDeviceManagementTypeParameter]**](GetAllowedInterfacesDeviceManagementTypeParameter.md) | Device management types configuration | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.virtual_device_type import VirtualDeviceType

# TODO update the JSON string below
json = "{}"
# create an instance of VirtualDeviceType from a JSON string
virtual_device_type_instance = VirtualDeviceType.from_json(json)
# print the JSON string representation of the object
print(VirtualDeviceType.to_json())

# convert the object into a dict
virtual_device_type_dict = virtual_device_type_instance.to_dict()
# create an instance of VirtualDeviceType from a dict
virtual_device_type_from_dict = VirtualDeviceType.from_dict(virtual_device_type_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


