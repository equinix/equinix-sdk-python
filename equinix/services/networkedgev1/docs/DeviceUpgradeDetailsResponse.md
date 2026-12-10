# DeviceUpgradeDetailsResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **str** | Unique Id of the upgrade. | [optional] 
**virtual_device_uuid** | **str** | Unique Id of the device. | [optional] 
**status** | [**DeviceUpgradeDetailsResponseStatus**](DeviceUpgradeDetailsResponseStatus.md) |  | [optional] 
**requested_date_time** | **datetime** | Requested date | [optional] 
**completiond_date_time** | **datetime** | Completion date | [optional] 
**requested_by** | **str** | Requested by. | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.device_upgrade_details_response import DeviceUpgradeDetailsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of DeviceUpgradeDetailsResponse from a JSON string
device_upgrade_details_response_instance = DeviceUpgradeDetailsResponse.from_json(json)
# print the JSON string representation of the object
print(DeviceUpgradeDetailsResponse.to_json())

# convert the object into a dict
device_upgrade_details_response_dict = device_upgrade_details_response_instance.to_dict()
# create an instance of DeviceUpgradeDetailsResponse from a dict
device_upgrade_details_response_from_dict = DeviceUpgradeDetailsResponse.from_dict(device_upgrade_details_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


