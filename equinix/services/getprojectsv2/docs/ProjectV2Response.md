# ProjectV2Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **str** | Project id | [optional] 
**project_name** | **str** | Project name | [optional] 
**inbox_resource** | **bool** | Inbox project or not | [optional] 
**parent_organization_id** | **str** | Parent organization id | [optional] 
**labels** | **Dict[str, str]** | Resource Labels as JSON key, value pairs | [optional] 
**silent_project** | **bool** | Whether the returned project is a SILENT project or not | [optional] 
**permissions** | [**List[ProjectV2ResponsePermissionsInner]**](ProjectV2ResponsePermissionsInner.md) | Available user permissions on the project resource, if requested by query param | [optional] 

## Example

```python
from equinix.services.getprojectsv2.models.project_v2_response import ProjectV2Response

# TODO update the JSON string below
json = "{}"
# create an instance of ProjectV2Response from a JSON string
project_v2_response_instance = ProjectV2Response.from_json(json)
# print the JSON string representation of the object
print(ProjectV2Response.to_json())

# convert the object into a dict
project_v2_response_dict = project_v2_response_instance.to_dict()
# create an instance of ProjectV2Response from a dict
project_v2_response_from_dict = ProjectV2Response.from_dict(project_v2_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


