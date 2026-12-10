# TagPointData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pay_load** | [**List[TagPointDataArrayCurrent]**](TagPointDataArrayCurrent.md) |  | [optional] 
**status** | [**TagPointDataStatus**](TagPointDataStatus.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.tag_point_data import TagPointData

# TODO update the JSON string below
json = "{}"
# create an instance of TagPointData from a JSON string
tag_point_data_instance = TagPointData.from_json(json)
# print the JSON string representation of the object
print(TagPointData.to_json())

# convert the object into a dict
tag_point_data_dict = tag_point_data_instance.to_dict()
# create an instance of TagPointData from a dict
tag_point_data_from_dict = TagPointData.from_dict(tag_point_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


