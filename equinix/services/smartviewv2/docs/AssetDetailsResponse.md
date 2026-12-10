# AssetDetailsResponse

response object for asset/details POST request

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pay_load** | [**AssetDetailsResponsePayLoad**](AssetDetailsResponsePayLoad.md) |  | [optional] 
**status** | [**AssetDetailsGetResponseStatus**](AssetDetailsGetResponseStatus.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.asset_details_response import AssetDetailsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AssetDetailsResponse from a JSON string
asset_details_response_instance = AssetDetailsResponse.from_json(json)
# print the JSON string representation of the object
print(AssetDetailsResponse.to_json())

# convert the object into a dict
asset_details_response_dict = asset_details_response_instance.to_dict()
# create an instance of AssetDetailsResponse from a dict
asset_details_response_from_dict = AssetDetailsResponse.from_dict(asset_details_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


