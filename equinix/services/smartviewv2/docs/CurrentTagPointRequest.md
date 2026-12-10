# CurrentTagPointRequest

request object for tagpoint/current POST request

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_no** | **str** | customer account number | [optional] 
**tag_ids** | **List[str]** |  | [optional] 
**ibx** | **str** | ibx code | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.current_tag_point_request import CurrentTagPointRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CurrentTagPointRequest from a JSON string
current_tag_point_request_instance = CurrentTagPointRequest.from_json(json)
# print the JSON string representation of the object
print(CurrentTagPointRequest.to_json())

# convert the object into a dict
current_tag_point_request_dict = current_tag_point_request_instance.to_dict()
# create an instance of CurrentTagPointRequest from a dict
current_tag_point_request_from_dict = CurrentTagPointRequest.from_dict(current_tag_point_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


