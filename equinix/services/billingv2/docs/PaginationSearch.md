# PaginationSearch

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
from equinix.services.billingv2.models.pagination_search import PaginationSearch

# TODO update the JSON string below
json = "{}"
# create an instance of PaginationSearch from a JSON string
pagination_search_instance = PaginationSearch.from_json(json)
# print the JSON string representation of the object
print(PaginationSearch.to_json())

# convert the object into a dict
pagination_search_dict = pagination_search_instance.to_dict()
# create an instance of PaginationSearch from a dict
pagination_search_from_dict = PaginationSearch.from_dict(pagination_search_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


