# AssetsSearchResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[AssetsSummary]**](AssetsSummary.md) |  | [optional] 
**page** | [**PageInfo**](PageInfo.md) |  | [optional] 
**links** | [**Links**](Links.md) |  | [optional] 

## Example

```python
from equinix.services.assetsv1.models.assets_search_response import AssetsSearchResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AssetsSearchResponse from a JSON string
assets_search_response_instance = AssetsSearchResponse.from_json(json)
# print the JSON string representation of the object
print(AssetsSearchResponse.to_json())

# convert the object into a dict
assets_search_response_dict = assets_search_response_instance.to_dict()
# create an instance of AssetsSearchResponse from a dict
assets_search_response_from_dict = AssetsSearchResponse.from_dict(assets_search_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


