# AssetDetailsTagPointData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pay_load** | [**List[TagPointDataArray]**](TagPointDataArray.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.asset_details_tag_point_data import AssetDetailsTagPointData

# TODO update the JSON string below
json = "{}"
# create an instance of AssetDetailsTagPointData from a JSON string
asset_details_tag_point_data_instance = AssetDetailsTagPointData.from_json(json)
# print the JSON string representation of the object
print(AssetDetailsTagPointData.to_json())

# convert the object into a dict
asset_details_tag_point_data_dict = asset_details_tag_point_data_instance.to_dict()
# create an instance of AssetDetailsTagPointData from a dict
asset_details_tag_point_data_from_dict = AssetDetailsTagPointData.from_dict(asset_details_tag_point_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


