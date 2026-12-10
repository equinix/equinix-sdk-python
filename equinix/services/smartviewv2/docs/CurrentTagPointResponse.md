# CurrentTagPointResponse

response object for tagpoint/current POST request

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total_count** | **object** | total number of current tag point | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.current_tag_point_response import CurrentTagPointResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CurrentTagPointResponse from a JSON string
current_tag_point_response_instance = CurrentTagPointResponse.from_json(json)
# print the JSON string representation of the object
print(CurrentTagPointResponse.to_json())

# convert the object into a dict
current_tag_point_response_dict = current_tag_point_response_instance.to_dict()
# create an instance of CurrentTagPointResponse from a dict
current_tag_point_response_from_dict = CurrentTagPointResponse.from_dict(current_tag_point_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


