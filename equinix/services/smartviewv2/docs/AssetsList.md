# AssetsList


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pay_load** | [**AssetsListPayLoad**](AssetsListPayLoad.md) |  | [optional] 
**status** | [**AssetsListStatus**](AssetsListStatus.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.assets_list import AssetsList

# TODO update the JSON string below
json = "{}"
# create an instance of AssetsList from a JSON string
assets_list_instance = AssetsList.from_json(json)
# print the JSON string representation of the object
print(AssetsList.to_json())

# convert the object into a dict
assets_list_dict = assets_list_instance.to_dict()
# create an instance of AssetsList from a dict
assets_list_from_dict = AssetsList.from_dict(assets_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


