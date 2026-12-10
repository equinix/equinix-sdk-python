# AssetsArray


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**asset_id** | **str** | The assetid is the circuit number, sensor id, asset id, asset id for type circuit, sensor, electrical and mechanical resp. | [optional] 
**type** | **str** |  | [optional] 
**asset_label** | **str** | Asset Label is the Circuit display label, Sensor ID, and Asset ID for types circuit, sensor, electrical and mechanical resp. | [optional] 
**asset_classification** | **str** | Asset classification is electrical or mechanical | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.assets_array import AssetsArray

# TODO update the JSON string below
json = "{}"
# create an instance of AssetsArray from a JSON string
assets_array_instance = AssetsArray.from_json(json)
# print the JSON string representation of the object
print(AssetsArray.to_json())

# convert the object into a dict
assets_array_dict = assets_array_instance.to_dict()
# create an instance of AssetsArray from a dict
assets_array_from_dict = AssetsArray.from_dict(assets_array_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


