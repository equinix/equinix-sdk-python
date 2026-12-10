# AssetDetailsResponsePayLoad


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total_count** | **int** | total number of assets that match the request filters | [optional] 
**asset_details** | [**List[AssetDetails]**](AssetDetails.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.asset_details_response_pay_load import AssetDetailsResponsePayLoad

# TODO update the JSON string below
json = "{}"
# create an instance of AssetDetailsResponsePayLoad from a JSON string
asset_details_response_pay_load_instance = AssetDetailsResponsePayLoad.from_json(json)
# print the JSON string representation of the object
print(AssetDetailsResponsePayLoad.to_json())

# convert the object into a dict
asset_details_response_pay_load_dict = asset_details_response_pay_load_instance.to_dict()
# create an instance of AssetDetailsResponsePayLoad from a dict
asset_details_response_pay_load_from_dict = AssetDetailsResponsePayLoad.from_dict(asset_details_response_pay_load_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


