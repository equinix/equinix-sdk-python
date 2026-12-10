# VirtualDeviceACLDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Name of the virtual device associated with this template. | [optional] 
**uuid** | **str** | The unique Id of the virtual device associated with this template. | [optional] 
**interface_type** | [**VirtualDeviceACLDetailsInterfaceType**](VirtualDeviceACLDetailsInterfaceType.md) |  | [optional] 
**acl_status** | [**VirtualDeviceACLDetailsAclStatus**](VirtualDeviceACLDetailsAclStatus.md) |  | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.virtual_device_acl_details import VirtualDeviceACLDetails

# TODO update the JSON string below
json = "{}"
# create an instance of VirtualDeviceACLDetails from a JSON string
virtual_device_acl_details_instance = VirtualDeviceACLDetails.from_json(json)
# print the JSON string representation of the object
print(VirtualDeviceACLDetails.to_json())

# convert the object into a dict
virtual_device_acl_details_dict = virtual_device_acl_details_instance.to_dict()
# create an instance of VirtualDeviceACLDetails from a dict
virtual_device_acl_details_from_dict = VirtualDeviceACLDetails.from_dict(virtual_device_acl_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


