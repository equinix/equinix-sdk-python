# AssetDetailsRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_no** | **str** | customer account number | [optional] 
**ibx** | **str** | ibx code | [optional] 
**classification** | **str** | asset classification | [optional] 
**asset_ids** | **List[str]** |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.asset_details_request import AssetDetailsRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AssetDetailsRequest from a JSON string
asset_details_request_instance = AssetDetailsRequest.from_json(json)
# print the JSON string representation of the object
print(AssetDetailsRequest.to_json())

# convert the object into a dict
asset_details_request_dict = asset_details_request_instance.to_dict()
# create an instance of AssetDetailsRequest from a dict
asset_details_request_from_dict = AssetDetailsRequest.from_dict(asset_details_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


