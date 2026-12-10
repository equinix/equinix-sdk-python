# SupportPlanResponse

Support plan response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[Supports]**](Supports.md) |  | [optional] 
**pagination** | [**Pagination**](Pagination.md) |  | [optional] 

## Example

```python
from equinix.services.supportplansv2.models.support_plan_response import SupportPlanResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SupportPlanResponse from a JSON string
support_plan_response_instance = SupportPlanResponse.from_json(json)
# print the JSON string representation of the object
print(SupportPlanResponse.to_json())

# convert the object into a dict
support_plan_response_dict = support_plan_response_instance.to_dict()
# create an instance of SupportPlanResponse from a dict
support_plan_response_from_dict = SupportPlanResponse.from_dict(support_plan_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


