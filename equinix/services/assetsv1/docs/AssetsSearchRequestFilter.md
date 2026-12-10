# AssetsSearchRequestFilter

assets search filter.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ibxs** | **List[str]** | List of IBX to be filtered. | [optional] 
**cages** | **List[str]** | List of cages to be filtered. | [optional] 
**product_types** | [**List[AssetsSearchRequestFilterProductTypesInner]**](AssetsSearchRequestFilterProductTypesInner.md) | List of product types to be filtered. | [optional] 
**date_range** | [**AssetsSearchRequestFilterDateRange**](AssetsSearchRequestFilterDateRange.md) |  | [optional] 

## Example

```python
from equinix.services.assetsv1.models.assets_search_request_filter import AssetsSearchRequestFilter

# TODO update the JSON string below
json = "{}"
# create an instance of AssetsSearchRequestFilter from a JSON string
assets_search_request_filter_instance = AssetsSearchRequestFilter.from_json(json)
# print the JSON string representation of the object
print(AssetsSearchRequestFilter.to_json())

# convert the object into a dict
assets_search_request_filter_dict = assets_search_request_filter_instance.to_dict()
# create an instance of AssetsSearchRequestFilter from a dict
assets_search_request_filter_from_dict = AssetsSearchRequestFilter.from_dict(assets_search_request_filter_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


