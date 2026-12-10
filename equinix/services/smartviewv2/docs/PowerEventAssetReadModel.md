# PowerEventAssetReadModel

Asset information associated with a power event

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ibx** | **str** | IBX code where the asset is located | [optional] 
**asset_uid** | **str** | Unique identifier of the asset | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.power_event_asset_read_model import PowerEventAssetReadModel

# TODO update the JSON string below
json = "{}"
# create an instance of PowerEventAssetReadModel from a JSON string
power_event_asset_read_model_instance = PowerEventAssetReadModel.from_json(json)
# print the JSON string representation of the object
print(PowerEventAssetReadModel.to_json())

# convert the object into a dict
power_event_asset_read_model_dict = power_event_asset_read_model_instance.to_dict()
# create an instance of PowerEventAssetReadModel from a dict
power_event_asset_read_model_from_dict = PowerEventAssetReadModel.from_dict(power_event_asset_read_model_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


