# PageInfo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**limit** | **int** | Starting count based on offset. | [optional] 
**offset** | **int** | Limit count per page. | [optional] 
**total** | **int** | Matching record count / total number records matched with filter. | [optional] 
**sorts** | [**List[PageInfoSortsInner]**](PageInfoSortsInner.md) |  | [optional] 

## Example

```python
from equinix.services.assetsv1.models.page_info import PageInfo

# TODO update the JSON string below
json = "{}"
# create an instance of PageInfo from a JSON string
page_info_instance = PageInfo.from_json(json)
# print the JSON string representation of the object
print(PageInfo.to_json())

# convert the object into a dict
page_info_dict = page_info_instance.to_dict()
# create an instance of PageInfo from a dict
page_info_from_dict = PageInfo.from_dict(page_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


