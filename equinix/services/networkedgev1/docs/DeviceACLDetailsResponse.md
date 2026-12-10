# DeviceACLDetailsResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The name of the ACL template. | [optional] 
**uuid** | **str** | The unique Id of the ACL template. | [optional] 
**description** | **str** | The description of the ACL template. | [optional] 
**inbound_rules** | [**List[InboundRules]**](InboundRules.md) | An array of inbound rules | [optional] 
**created_by** | **str** | Created by | [optional] 
**created_date_time** | **datetime** | Created date | [optional] 
**status** | [**DeviceACLDetailsResponseStatus**](DeviceACLDetailsResponseStatus.md) |  | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.device_acl_details_response import DeviceACLDetailsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of DeviceACLDetailsResponse from a JSON string
device_acl_details_response_instance = DeviceACLDetailsResponse.from_json(json)
# print the JSON string representation of the object
print(DeviceACLDetailsResponse.to_json())

# convert the object into a dict
device_acl_details_response_dict = device_acl_details_response_instance.to_dict()
# create an instance of DeviceACLDetailsResponse from a dict
device_acl_details_response_from_dict = DeviceACLDetailsResponse.from_dict(device_acl_details_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


