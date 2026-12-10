# AlarmAssetDetails

asset details

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | asset id | [optional] 
**type** | **str** | asset type | [optional] 
**classification** | **str** | asset classification | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.alarm_asset_details import AlarmAssetDetails

# TODO update the JSON string below
json = "{}"
# create an instance of AlarmAssetDetails from a JSON string
alarm_asset_details_instance = AlarmAssetDetails.from_json(json)
# print the JSON string representation of the object
print(AlarmAssetDetails.to_json())

# convert the object into a dict
alarm_asset_details_dict = alarm_asset_details_instance.to_dict()
# create an instance of AlarmAssetDetails from a dict
alarm_asset_details_from_dict = AlarmAssetDetails.from_dict(alarm_asset_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


