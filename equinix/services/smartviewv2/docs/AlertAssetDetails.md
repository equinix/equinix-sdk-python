# AlertAssetDetails

asset details

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | asset id | [optional] 
**type** | **str** | asset type | [optional] 
**classification** | **str** | asset classification | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.alert_asset_details import AlertAssetDetails

# TODO update the JSON string below
json = "{}"
# create an instance of AlertAssetDetails from a JSON string
alert_asset_details_instance = AlertAssetDetails.from_json(json)
# print the JSON string representation of the object
print(AlertAssetDetails.to_json())

# convert the object into a dict
alert_asset_details_dict = alert_asset_details_instance.to_dict()
# create an instance of AlertAssetDetails from a dict
alert_asset_details_from_dict = AlertAssetDetails.from_dict(alert_asset_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


