# AssetReadModel


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ibx** | **str** | ibx | [optional] 
**asset_uid** | **str** | asset unique id | [optional] 
**asset_type** | **str** | asset type | [optional] 
**asset_classification** | **str** | asset classification | [optional] 
**asset_region** | **str** | asset region | [optional] 
**asset_under_maintenance** | **bool** | asset was under maintenance during alert processing | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.asset_read_model import AssetReadModel

# TODO update the JSON string below
json = "{}"
# create an instance of AssetReadModel from a JSON string
asset_read_model_instance = AssetReadModel.from_json(json)
# print the JSON string representation of the object
print(AssetReadModel.to_json())

# convert the object into a dict
asset_read_model_dict = asset_read_model_instance.to_dict()
# create an instance of AssetReadModel from a dict
asset_read_model_from_dict = AssetReadModel.from_dict(asset_read_model_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


