# AssetDetailsGetResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pay_load** | [**AssetDetailsGetResponsePayLoad**](AssetDetailsGetResponsePayLoad.md) |  | [optional] 
**status** | [**AssetDetailsGetResponseStatus**](AssetDetailsGetResponseStatus.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.asset_details_get_response import AssetDetailsGetResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AssetDetailsGetResponse from a JSON string
asset_details_get_response_instance = AssetDetailsGetResponse.from_json(json)
# print the JSON string representation of the object
print(AssetDetailsGetResponse.to_json())

# convert the object into a dict
asset_details_get_response_dict = asset_details_get_response_instance.to_dict()
# create an instance of AssetDetailsGetResponse from a dict
asset_details_get_response_from_dict = AssetDetailsGetResponse.from_dict(asset_details_get_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


