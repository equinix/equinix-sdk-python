# Pagination

Represents pagination component of the paginated response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**offset** | **int** | The number of elements to skip. | 
**limit** | **int** | The page size. | 
**total** | **int** | The total number of elements in the result set. | 
**next** | **str** | Represents a relative link to the next page. This can be empty if there is no next page available. | [optional] 
**previous** | **str** | Represents a relative link to the previous page. This can be empty if there is no previous page available. | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.pagination import Pagination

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


