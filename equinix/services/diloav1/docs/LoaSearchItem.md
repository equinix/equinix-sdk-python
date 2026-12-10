# LoaSearchItem

Search criteria body

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_and** | [**List[OrExpressionItem]**](OrExpressionItem.md) | Search criterion list | 

## Example

```python
from equinix.services.diloav1.models.loa_search_item import LoaSearchItem

# TODO update the JSON string below
json = "{}"
# create an instance of LoaSearchItem from a JSON string
loa_search_item_instance = LoaSearchItem.from_json(json)
# print the JSON string representation of the object
print(LoaSearchItem.to_json())

# convert the object into a dict
loa_search_item_dict = loa_search_item_instance.to_dict()
# create an instance of LoaSearchItem from a dict
loa_search_item_from_dict = LoaSearchItem.from_dict(loa_search_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


