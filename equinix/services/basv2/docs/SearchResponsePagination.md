# SearchResponsePagination

Pagination info

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**offset** | **int** | It is the starting point of the collection returned fromt the server. | [optional] 
**limit** | **int** | The page size. | [optional] 
**total** | **int** | The total number of results. | [optional] 

## Example

```python
from equinix.services.basv2.models.search_response_pagination import SearchResponsePagination

# TODO update the JSON string below
json = "{}"
# create an instance of SearchResponsePagination from a JSON string
search_response_pagination_instance = SearchResponsePagination.from_json(json)
# print the JSON string representation of the object
print(SearchResponsePagination.to_json())

# convert the object into a dict
search_response_pagination_dict = search_response_pagination_instance.to_dict()
# create an instance of SearchResponsePagination from a dict
search_response_pagination_from_dict = SearchResponsePagination.from_dict(search_response_pagination_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


