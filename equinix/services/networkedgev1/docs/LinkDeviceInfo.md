# LinkDeviceInfo

Unique Id of a device.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**asn** | **int** | The ASN number of the device. The request will fail if you provide a new ASN for a device that already has an ASN. | [optional] 
**device_uuid** | **str** | device | 
**interface_id** | **int** | Any available interface of the device. | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.link_device_info import LinkDeviceInfo

# TODO update the JSON string below
json = "{}"
# create an instance of LinkDeviceInfo from a JSON string
link_device_info_instance = LinkDeviceInfo.from_json(json)
# print the JSON string representation of the object
print(LinkDeviceInfo.to_json())

# convert the object into a dict
link_device_info_dict = link_device_info_instance.to_dict()
# create an instance of LinkDeviceInfo from a dict
link_device_info_from_dict = LinkDeviceInfo.from_dict(link_device_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


