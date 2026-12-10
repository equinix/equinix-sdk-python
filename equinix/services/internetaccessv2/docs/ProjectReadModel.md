# ProjectReadModel


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | **str** | Project URI | 
**project_id** | **str** | identifier of the project | 
**project_name** | **str** | name of the project | [optional] 
**parent_organization_id** | **str** |  | [optional] 
**parent_organization_name** | **str** | Name of the parent organization | [optional] 

## Example

```python
from equinix.services.internetaccessv2.models.project_read_model import ProjectReadModel

# TODO update the JSON string below
json = "{}"
# create an instance of ProjectReadModel from a JSON string
project_read_model_instance = ProjectReadModel.from_json(json)
# print the JSON string representation of the object
print(ProjectReadModel.to_json())

# convert the object into a dict
project_read_model_dict = project_read_model_instance.to_dict()
# create an instance of ProjectReadModel from a dict
project_read_model_from_dict = ProjectReadModel.from_dict(project_read_model_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


