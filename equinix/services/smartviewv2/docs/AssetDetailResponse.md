# AssetDetailResponse

response object for asset/details POST request

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pay_load** | [**AssetDetailResponsePayLoad**](AssetDetailResponsePayLoad.md) |  | [optional] 
**status** | [**AssetDetailsGetResponseStatus**](AssetDetailsGetResponseStatus.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.asset_detail_response import AssetDetailResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AssetDetailResponse from a JSON string
asset_detail_response_instance = AssetDetailResponse.from_json(json)
# print the JSON string representation of the object
print(AssetDetailResponse.to_json())

# convert the object into a dict
asset_detail_response_dict = asset_detail_response_instance.to_dict()
# create an instance of AssetDetailResponse from a dict
asset_detail_response_from_dict = AssetDetailResponse.from_dict(asset_detail_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


