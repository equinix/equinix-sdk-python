# GetACLTemplateResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pagination** | [**PaginationResponse**](PaginationResponse.md) |  | 
**data** | [**List[DeviceACLDetailsResponse]**](DeviceACLDetailsResponse.md) | Array of available ACL templates | 

## Example

```python
from equinix.services.networkedgev1.models.get_acl_template_response import GetACLTemplateResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GetACLTemplateResponse from a JSON string
get_acl_template_response_instance = GetACLTemplateResponse.from_json(json)
# print the JSON string representation of the object
print(GetACLTemplateResponse.to_json())

# convert the object into a dict
get_acl_template_response_dict = get_acl_template_response_instance.to_dict()
# create an instance of GetACLTemplateResponse from a dict
get_acl_template_response_from_dict = GetACLTemplateResponse.from_dict(get_acl_template_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


