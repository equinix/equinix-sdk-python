# TagPointMessageData

tag-point message data

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | message type | [default to 'tag-point']
**data** | [**TagPoint**](TagPoint.md) |  | 

## Example

```python
from equinix.services.smartviewv2.models.tag_point_message_data import TagPointMessageData

# TODO update the JSON string below
json = "{}"
# create an instance of TagPointMessageData from a JSON string
tag_point_message_data_instance = TagPointMessageData.from_json(json)
# print the JSON string representation of the object
print(TagPointMessageData.to_json())

# convert the object into a dict
tag_point_message_data_dict = tag_point_message_data_instance.to_dict()
# create an instance of TagPointMessageData from a dict
tag_point_message_data_from_dict = TagPointMessageData.from_dict(tag_point_message_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


