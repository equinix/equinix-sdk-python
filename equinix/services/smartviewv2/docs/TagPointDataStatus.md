# TagPointDataStatus


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**EnvironmentDataResponseStatusType**](EnvironmentDataResponseStatusType.md) |  | [optional] 
**statuscode** | **float** | [1000|3001|3002|3003|4000] are the possible status codes | [optional] 
**msg** | **str** | [Ok|Permission Denied|Invalid Account number|Invalid IBX|Invalid LevelType|Invalid LevelValue|Invalid Interval|Invalid From/To Date|INVALID_SESSION|INVALID_SESSION_IBX|INTERNAL_ERROR] are the | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.tag_point_data_status import TagPointDataStatus

# TODO update the JSON string below
json = "{}"
# create an instance of TagPointDataStatus from a JSON string
tag_point_data_status_instance = TagPointDataStatus.from_json(json)
# print the JSON string representation of the object
print(TagPointDataStatus.to_json())

# convert the object into a dict
tag_point_data_status_dict = tag_point_data_status_instance.to_dict()
# create an instance of TagPointDataStatus from a dict
tag_point_data_status_from_dict = TagPointDataStatus.from_dict(tag_point_data_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


