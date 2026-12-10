# AssetLocation

Geographic data for the product.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ibx** | **str** | Two-letter prefix for the ibx in which the IP block is located. | 

## Example

```python
from equinix.services.internetaccessv1.models.asset_location import AssetLocation

# TODO update the JSON string below
json = "{}"
# create an instance of AssetLocation from a JSON string
asset_location_instance = AssetLocation.from_json(json)
# print the JSON string representation of the object
print(AssetLocation.to_json())

# convert the object into a dict
asset_location_dict = asset_location_instance.to_dict()
# create an instance of AssetLocation from a dict
asset_location_from_dict = AssetLocation.from_dict(asset_location_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


