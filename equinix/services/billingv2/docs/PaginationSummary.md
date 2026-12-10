# PaginationSummary

Pagination

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**offset** | **int** |  | [optional] 
**limit** | **int** |  | [optional] 
**total** | **int** |  | [optional] 
**next** | **str** |  | [optional] 
**previous** | **str** |  | [optional] 

## Example

```python
from equinix.services.billingv2.models.pagination_summary import PaginationSummary

# TODO update the JSON string below
json = "{}"
# create an instance of PaginationSummary from a JSON string
pagination_summary_instance = PaginationSummary.from_json(json)
# print the JSON string representation of the object
print(PaginationSummary.to_json())

# convert the object into a dict
pagination_summary_dict = pagination_summary_instance.to_dict()
# create an instance of PaginationSummary from a dict
pagination_summary_from_dict = PaginationSummary.from_dict(pagination_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


