# VirtualDeviceInternalPatchRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**core** | **int** | Use this field to resize your device. When you call this API for device resizing, you cannot change other fields simultaneously. | [optional] 
**notifications** | **List[str]** |  | [optional] 
**term_length** | **str** | Term length in months. | [optional] 
**term_length_effective_immediate** | **bool** | By default, this field is true. Set it to false if you want to change the term length at the end of the current term. You cannot downgrade the term length before the end of your current term. | [optional] 
**virtual_device_name** | **str** | Virtual device name. This should be a minimum of 3 and a maximum of 50 characters. | [optional] 
**cluster_name** | **str** | Cluster name. This should be a minimum of 3 and a maximum of 50 characters. | [optional] 
**status** | [**VirtualDeviceInternalPatchRequestStatus**](VirtualDeviceInternalPatchRequestStatus.md) |  | [optional] 
**auto_renewal_opt_out** | **bool** | By default, the autoRenewalOptOut field is false. Set it to true if you do not want to automatically renew your terms. Your device will move to a monthly cycle at the expiration of the current terms. | [optional] 
**vendor_config** | [**VirtualDeviceInternalPatchRequestVendorConfig**](VirtualDeviceInternalPatchRequestVendorConfig.md) |  | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.virtual_device_internal_patch_request import VirtualDeviceInternalPatchRequest

# TODO update the JSON string below
json = "{}"
# create an instance of VirtualDeviceInternalPatchRequest from a JSON string
virtual_device_internal_patch_request_instance = VirtualDeviceInternalPatchRequest.from_json(json)
# print the JSON string representation of the object
print(VirtualDeviceInternalPatchRequest.to_json())

# convert the object into a dict
virtual_device_internal_patch_request_dict = virtual_device_internal_patch_request_instance.to_dict()
# create an instance of VirtualDeviceInternalPatchRequest from a dict
virtual_device_internal_patch_request_from_dict = VirtualDeviceInternalPatchRequest.from_dict(virtual_device_internal_patch_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


