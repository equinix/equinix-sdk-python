# AssetDetails

Asset Details includes Tag Points with Data for the asset

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**asset_id** | **str** | asset id for the Asset | [optional] 
**asset_type** | **str** | Template Name for the asset | [optional] 
**user_pref_time_zone** | **str** | Time zone for the user | [optional] 
**tags** | [**List[TagPointDataArray]**](TagPointDataArray.md) | List of tag points for the Asset | [optional] 
**last_maintenance_date** | **datetime** | Datetime when the machine had its last maintenance | [optional] 
**manufacturer_name** | **str** | Manufacturer name for the Asset | [optional] 
**equipment_model_number** | **str** | Equipment Model Number | [optional] 
**equipment_serial_number** | **str** | Equipment Serial Number | [optional] 
**alarm_last_triggered_time** | **str** | Datetime when the latest alarm was triggered on the asset | [optional] 
**alarm_last_processed_time** | **str** | Datetime when the latest alarm was processed on the asset | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.asset_details import AssetDetails

# TODO update the JSON string below
json = "{}"
# create an instance of AssetDetails from a JSON string
asset_details_instance = AssetDetails.from_json(json)
# print the JSON string representation of the object
print(AssetDetails.to_json())

# convert the object into a dict
asset_details_dict = asset_details_instance.to_dict()
# create an instance of AssetDetails from a dict
asset_details_from_dict = AssetDetails.from_dict(asset_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


