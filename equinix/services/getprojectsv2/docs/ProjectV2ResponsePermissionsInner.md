# ProjectV2ResponsePermissionsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**actions** | **List[str]** | Permission | [optional] 
**resource_type** | **str** | Resource type | [optional] 

## Example

```python
from equinix.services.getprojectsv2.models.project_v2_response_permissions_inner import ProjectV2ResponsePermissionsInner

# TODO update the JSON string below
json = "{}"
# create an instance of ProjectV2ResponsePermissionsInner from a JSON string
project_v2_response_permissions_inner_instance = ProjectV2ResponsePermissionsInner.from_json(json)
# print the JSON string representation of the object
print(ProjectV2ResponsePermissionsInner.to_json())

# convert the object into a dict
project_v2_response_permissions_inner_dict = project_v2_response_permissions_inner_instance.to_dict()
# create an instance of ProjectV2ResponsePermissionsInner from a dict
project_v2_response_permissions_inner_from_dict = ProjectV2ResponsePermissionsInner.from_dict(project_v2_response_permissions_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


