# TagPointDataArray

Tag Point is a property of the Asset it is linked to.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **str** | Current data value for the tag point | [optional] 
**tag_id** | **str** | ID for the tagPoint - Unique Identifier for the Tag Point | [optional] 
**tag_display_name** | **str** | Generic label for the tag point | [optional] 
**uom** | **str** | Unit of measure for the data value for the tag point | [optional] 
**alarm_status** | **str** | Generic label for the tag point | [optional] 
**reading_time** | **str** | date time when the tag point value was read from the device. | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.tag_point_data_array import TagPointDataArray

# TODO update the JSON string below
json = "{}"
# create an instance of TagPointDataArray from a JSON string
tag_point_data_array_instance = TagPointDataArray.from_json(json)
# print the JSON string representation of the object
print(TagPointDataArray.to_json())

# convert the object into a dict
tag_point_data_array_dict = tag_point_data_array_instance.to_dict()
# create an instance of TagPointDataArray from a dict
tag_point_data_array_from_dict = TagPointDataArray.from_dict(tag_point_data_array_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


