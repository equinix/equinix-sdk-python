# AssetsSearchRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filter** | [**AssetsSearchRequestFilter**](AssetsSearchRequestFilter.md) |  | [optional] 

## Example

```python
from equinix.services.assetsv1.models.assets_search_request import AssetsSearchRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AssetsSearchRequest from a JSON string
assets_search_request_instance = AssetsSearchRequest.from_json(json)
# print the JSON string representation of the object
print(AssetsSearchRequest.to_json())

# convert the object into a dict
assets_search_request_dict = assets_search_request_instance.to_dict()
# create an instance of AssetsSearchRequest from a dict
assets_search_request_from_dict = AssetsSearchRequest.from_dict(assets_search_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


