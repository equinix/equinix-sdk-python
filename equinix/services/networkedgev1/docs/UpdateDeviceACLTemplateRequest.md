# UpdateDeviceACLTemplateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**acl_details** | [**List[ACLDetails]**](ACLDetails.md) | An array of ACLs. | 

## Example

```python
from equinix.services.networkedgev1.models.update_device_acl_template_request import UpdateDeviceACLTemplateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateDeviceACLTemplateRequest from a JSON string
update_device_acl_template_request_instance = UpdateDeviceACLTemplateRequest.from_json(json)
# print the JSON string representation of the object
print(UpdateDeviceACLTemplateRequest.to_json())

# convert the object into a dict
update_device_acl_template_request_dict = update_device_acl_template_request_instance.to_dict()
# create an instance of UpdateDeviceACLTemplateRequest from a dict
update_device_acl_template_request_from_dict = UpdateDeviceACLTemplateRequest.from_dict(update_device_acl_template_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


