# PageableAndSortableLoa

Pageable Letter of Authorization list

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pagination** | [**Pagination**](Pagination.md) |  | 
**sort** | [**List[Sort]**](Sort.md) | Search results sorting settings. | 
**data** | [**List[Loa]**](Loa.md) | Data set containing Digital LOA documents. | 

## Example

```python
from equinix.services.diloav1.models.pageable_and_sortable_loa import PageableAndSortableLoa

# TODO update the JSON string below
json = "{}"
# create an instance of PageableAndSortableLoa from a JSON string
pageable_and_sortable_loa_instance = PageableAndSortableLoa.from_json(json)
# print the JSON string representation of the object
print(PageableAndSortableLoa.to_json())

# convert the object into a dict
pageable_and_sortable_loa_dict = pageable_and_sortable_loa_instance.to_dict()
# create an instance of PageableAndSortableLoa from a dict
pageable_and_sortable_loa_from_dict = PageableAndSortableLoa.from_dict(pageable_and_sortable_loa_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


