# VirtualDeviceInternalPatchRequestVendorConfig

vendor config properties

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**disable_password** | **bool** | Disable device password. | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.virtual_device_internal_patch_request_vendor_config import VirtualDeviceInternalPatchRequestVendorConfig

# TODO update the JSON string below
json = "{}"
# create an instance of VirtualDeviceInternalPatchRequestVendorConfig from a JSON string
virtual_device_internal_patch_request_vendor_config_instance = VirtualDeviceInternalPatchRequestVendorConfig.from_json(json)
# print the JSON string representation of the object
print(VirtualDeviceInternalPatchRequestVendorConfig.to_json())

# convert the object into a dict
virtual_device_internal_patch_request_vendor_config_dict = virtual_device_internal_patch_request_vendor_config_instance.to_dict()
# create an instance of VirtualDeviceInternalPatchRequestVendorConfig from a dict
virtual_device_internal_patch_request_vendor_config_from_dict = VirtualDeviceInternalPatchRequestVendorConfig.from_dict(virtual_device_internal_patch_request_vendor_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


