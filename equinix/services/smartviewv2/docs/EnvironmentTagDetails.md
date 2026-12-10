# EnvironmentTagDetails

tag details

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | tag id | 
**display_name** | **str** | tag display name | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.environment_tag_details import EnvironmentTagDetails

# TODO update the JSON string below
json = "{}"
# create an instance of EnvironmentTagDetails from a JSON string
environment_tag_details_instance = EnvironmentTagDetails.from_json(json)
# print the JSON string representation of the object
print(EnvironmentTagDetails.to_json())

# convert the object into a dict
environment_tag_details_dict = environment_tag_details_instance.to_dict()
# create an instance of EnvironmentTagDetails from a dict
environment_tag_details_from_dict = EnvironmentTagDetails.from_dict(environment_tag_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


