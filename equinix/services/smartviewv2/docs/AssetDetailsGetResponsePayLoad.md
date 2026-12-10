# AssetDetailsGetResponsePayLoad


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
from equinix.services.smartviewv2.models.asset_details_get_response_pay_load import AssetDetailsGetResponsePayLoad

# TODO update the JSON string below
json = "{}"
# create an instance of AssetDetailsGetResponsePayLoad from a JSON string
asset_details_get_response_pay_load_instance = AssetDetailsGetResponsePayLoad.from_json(json)
# print the JSON string representation of the object
print(AssetDetailsGetResponsePayLoad.to_json())

# convert the object into a dict
asset_details_get_response_pay_load_dict = asset_details_get_response_pay_load_instance.to_dict()
# create an instance of AssetDetailsGetResponsePayLoad from a dict
asset_details_get_response_pay_load_from_dict = AssetDetailsGetResponsePayLoad.from_dict(asset_details_get_response_pay_load_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


