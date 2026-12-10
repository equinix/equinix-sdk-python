# TagPoint

message data

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**stream_id** | **str** | unique message id | 
**ibx** | **str** | ibx | 
**tag** | [**TagDetails**](TagDetails.md) |  | 
**reading** | [**TagPointValueWithUnit**](TagPointValueWithUnit.md) |  | 
**reading_time** | **str** | message reading time | 
**data_quality** | **str** | data quality - Good | Bad | Uncertain | 

## Example

```python
from equinix.services.smartviewv2.models.tag_point import TagPoint

# TODO update the JSON string below
json = "{}"
# create an instance of TagPoint from a JSON string
tag_point_instance = TagPoint.from_json(json)
# print the JSON string representation of the object
print(TagPoint.to_json())

# convert the object into a dict
tag_point_dict = tag_point_instance.to_dict()
# create an instance of TagPoint from a dict
tag_point_from_dict = TagPoint.from_dict(tag_point_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


