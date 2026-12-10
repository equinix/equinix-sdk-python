# LoaSearch

Search criteria body

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filter** | [**LoaSearchItem**](LoaSearchItem.md) |  | 

## Example

```python
from equinix.services.diloav1.models.loa_search import LoaSearch

# TODO update the JSON string below
json = "{}"
# create an instance of LoaSearch from a JSON string
loa_search_instance = LoaSearch.from_json(json)
# print the JSON string representation of the object
print(LoaSearch.to_json())

# convert the object into a dict
loa_search_dict = loa_search_instance.to_dict()
# create an instance of LoaSearch from a dict
loa_search_from_dict = LoaSearch.from_dict(loa_search_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


