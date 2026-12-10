# EnvironmentAssetDetails

asset details

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | asset id | 
**level** | **str** | asset level | 

## Example

```python
from equinix.services.smartviewv2.models.environment_asset_details import EnvironmentAssetDetails

# TODO update the JSON string below
json = "{}"
# create an instance of EnvironmentAssetDetails from a JSON string
environment_asset_details_instance = EnvironmentAssetDetails.from_json(json)
# print the JSON string representation of the object
print(EnvironmentAssetDetails.to_json())

# convert the object into a dict
environment_asset_details_dict = environment_asset_details_instance.to_dict()
# create an instance of EnvironmentAssetDetails from a dict
environment_asset_details_from_dict = EnvironmentAssetDetails.from_dict(environment_asset_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


