# Pagination

Pagination

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**offset** | **int** | Index of the first item returned in the response. | 
**limit** | **int** | Maximum number of items returned per page. | 
**total** | **int** | Total number of items returned. | 
**next** | **str** | Link to the next page of the collection | [optional] 
**previous** | **str** | Link to the previous page of the collection | [optional] 

## Example

```python
from equinix.services.diloav1.models.pagination import Pagination

# TODO update the JSON string below
json = "{}"
# create an instance of Pagination from a JSON string
pagination_instance = Pagination.from_json(json)
# print the JSON string representation of the object
print(Pagination.to_json())

# convert the object into a dict
pagination_dict = pagination_instance.to_dict()
# create an instance of Pagination from a dict
pagination_from_dict = Pagination.from_dict(pagination_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


