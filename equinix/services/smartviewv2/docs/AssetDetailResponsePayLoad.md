# AssetDetailResponsePayLoad


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**asset_details** | [**List[AssetDetails]**](AssetDetails.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.asset_detail_response_pay_load import AssetDetailResponsePayLoad

# TODO update the JSON string below
json = "{}"
# create an instance of AssetDetailResponsePayLoad from a JSON string
asset_detail_response_pay_load_instance = AssetDetailResponsePayLoad.from_json(json)
# print the JSON string representation of the object
print(AssetDetailResponsePayLoad.to_json())

# convert the object into a dict
asset_detail_response_pay_load_dict = asset_detail_response_pay_load_instance.to_dict()
# create an instance of AssetDetailResponsePayLoad from a dict
asset_detail_response_pay_load_from_dict = AssetDetailResponsePayLoad.from_dict(asset_detail_response_pay_load_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


