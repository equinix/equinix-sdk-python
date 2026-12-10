# AssetsProperty

key/value pair representing assets property.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** | Key of the property. | 
**value** | **str** | Value of the property. | 
**tag** | **str** | Stands for a logical grouping on where the asset belogs to for a particular product. e.g - A-SIDE for Cross Connect. | [optional] 

## Example

```python
from equinix.services.assetsv1.models.assets_property import AssetsProperty

# TODO update the JSON string below
json = "{}"
# create an instance of AssetsProperty from a JSON string
assets_property_instance = AssetsProperty.from_json(json)
# print the JSON string representation of the object
print(AssetsProperty.to_json())

# convert the object into a dict
assets_property_dict = assets_property_instance.to_dict()
# create an instance of AssetsProperty from a dict
assets_property_from_dict = AssetsProperty.from_dict(assets_property_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


