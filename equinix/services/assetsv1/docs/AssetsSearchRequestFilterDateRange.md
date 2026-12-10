# AssetsSearchRequestFilterDateRange

Date range filter. The installed date should be within this data range.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**from_date** | **datetime** | Start date to filter the installed date. | 
**to_date** | **datetime** | End date to filter the installed date. | 

## Example

```python
from equinix.services.assetsv1.models.assets_search_request_filter_date_range import AssetsSearchRequestFilterDateRange

# TODO update the JSON string below
json = "{}"
# create an instance of AssetsSearchRequestFilterDateRange from a JSON string
assets_search_request_filter_date_range_instance = AssetsSearchRequestFilterDateRange.from_json(json)
# print the JSON string representation of the object
print(AssetsSearchRequestFilterDateRange.to_json())

# convert the object into a dict
assets_search_request_filter_date_range_dict = assets_search_request_filter_date_range_instance.to_dict()
# create an instance of AssetsSearchRequestFilterDateRange from a dict
assets_search_request_filter_date_range_from_dict = AssetsSearchRequestFilterDateRange.from_dict(assets_search_request_filter_date_range_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


