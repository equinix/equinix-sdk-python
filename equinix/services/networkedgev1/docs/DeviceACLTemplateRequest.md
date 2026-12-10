# DeviceACLTemplateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The ACL template name. | 
**description** | **str** | The ACL template description. | 
**project_id** | **str** | Customer project Id. Check your projectId under Resource Management on Equinix Portal. You should have access to a project to see or create assets under it. Equinix will assign a projectId if you do not provide one. | [optional] 
**inbound_rules** | [**List[InboundRules]**](InboundRules.md) | An array of inbound rules. | 

## Example

```python
from equinix.services.networkedgev1.models.device_acl_template_request import DeviceACLTemplateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DeviceACLTemplateRequest from a JSON string
device_acl_template_request_instance = DeviceACLTemplateRequest.from_json(json)
# print the JSON string representation of the object
print(DeviceACLTemplateRequest.to_json())

# convert the object into a dict
device_acl_template_request_dict = device_acl_template_request_instance.to_dict()
# create an instance of DeviceACLTemplateRequest from a dict
device_acl_template_request_from_dict = DeviceACLTemplateRequest.from_dict(device_acl_template_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


