# SearchPagination


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**offset** | **int** | Starting index of an item. First item is offset 0. Default value for offset is 0. | 
**limit** | **int** | The maximum number of items to return starting from the index denotes by the offset item. Default value for limit is 20. Upper limit is 1000 | 

## Example

```python
from equinix.services.smartviewv2.models.search_pagination import SearchPagination

# TODO update the JSON string below
json = "{}"
# create an instance of SearchPagination from a JSON string
search_pagination_instance = SearchPagination.from_json(json)
# print the JSON string representation of the object
print(SearchPagination.to_json())

# convert the object into a dict
search_pagination_dict = search_pagination_instance.to_dict()
# create an instance of SearchPagination from a dict
search_pagination_from_dict = SearchPagination.from_dict(search_pagination_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


