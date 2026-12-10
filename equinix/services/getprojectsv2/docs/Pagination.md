# Pagination


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**offset** | **int** | the data items would be fetched from the user input offset point | [optional] 
**limit** | **int** | max number of data items that can be fetched in current request | [optional] [default to 20]
**total** | **int** | total number of data items available | [optional] 
**previous** | **str** | Url to fetch previous set of paginated data | [optional] 
**next** | **str** | Url to fetch next set of paginated data | [optional] 

## Example

```python
from equinix.services.getprojectsv2.models.pagination import Pagination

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


