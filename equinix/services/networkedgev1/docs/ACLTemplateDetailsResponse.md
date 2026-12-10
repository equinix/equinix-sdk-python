# ACLTemplateDetailsResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The name of the ACL template. | [optional] 
**uuid** | **str** | The unique Id of the ACL template. | [optional] 
**description** | **str** | The description of the ACL template. | [optional] 
**inbound_rules** | [**List[InboundRules]**](InboundRules.md) | An array of inbound rules | [optional] 
**virtual_device_details** | [**List[VirtualDeviceACLDetails]**](VirtualDeviceACLDetails.md) | The array of devices associated with this ACL template | [optional] 
**created_by** | **str** | Created by | [optional] 
**created_date_time** | **datetime** | Created date | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.acl_template_details_response import ACLTemplateDetailsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ACLTemplateDetailsResponse from a JSON string
acl_template_details_response_instance = ACLTemplateDetailsResponse.from_json(json)
# print the JSON string representation of the object
print(ACLTemplateDetailsResponse.to_json())

# convert the object into a dict
acl_template_details_response_dict = acl_template_details_response_instance.to_dict()
# create an instance of ACLTemplateDetailsResponse from a dict
acl_template_details_response_from_dict = ACLTemplateDetailsResponse.from_dict(acl_template_details_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


