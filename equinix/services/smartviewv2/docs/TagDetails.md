# TagDetails

tag details

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | tag id | 
**display_name** | **str** | tag display name | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.tag_details import TagDetails

# TODO update the JSON string below
json = "{}"
# create an instance of TagDetails from a JSON string
tag_details_instance = TagDetails.from_json(json)
# print the JSON string representation of the object
print(TagDetails.to_json())

# convert the object into a dict
tag_details_dict = tag_details_instance.to_dict()
# create an instance of TagDetails from a dict
tag_details_from_dict = TagDetails.from_dict(tag_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


