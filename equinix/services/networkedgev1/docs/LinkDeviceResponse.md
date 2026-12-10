# LinkDeviceResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**device_uuid** | **str** | A device that is part of the device linked group | [optional] 
**device_name** | **str** | Device name | [optional] 
**metro_code** | **str** | Metro Code | [optional] 
**metro_name** | **str** | Name of the metro. | [optional] 
**device_type_code** | [**DeviceTypeCode**](DeviceTypeCode.md) |  | [optional] 
**category** | [**LinkDeviceResponseCategory**](LinkDeviceResponseCategory.md) |  | [optional] 
**ip_assigned** | **str** | Assigned IP address | [optional] 
**interface_id** | **int** | Interface ID | [optional] 
**status** | [**LinkDeviceResponseStatus**](LinkDeviceResponseStatus.md) |  | [optional] 
**device_management_type** | [**LinkDeviceResponseDeviceManagementType**](LinkDeviceResponseDeviceManagementType.md) |  | [optional] 
**network_scope** | **str** | Network scope | [optional] 
**is_device_accessible** | **bool** | Whether the device is accessible | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.link_device_response import LinkDeviceResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkDeviceResponse from a JSON string
link_device_response_instance = LinkDeviceResponse.from_json(json)
# print the JSON string representation of the object
print(LinkDeviceResponse.to_json())

# convert the object into a dict
link_device_response_dict = link_device_response_instance.to_dict()
# create an instance of LinkDeviceResponse from a dict
link_device_response_from_dict = LinkDeviceResponse.from_dict(link_device_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


