# AssetsListPayLoad


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**classification** | **str** | asset classification for the Electrical and Mechanical | [optional] 
**categories** | [**List[Category]**](Category.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.assets_list_pay_load import AssetsListPayLoad

# TODO update the JSON string below
json = "{}"
# create an instance of AssetsListPayLoad from a JSON string
assets_list_pay_load_instance = AssetsListPayLoad.from_json(json)
# print the JSON string representation of the object
print(AssetsListPayLoad.to_json())

# convert the object into a dict
assets_list_pay_load_dict = assets_list_pay_load_instance.to_dict()
# create an instance of AssetsListPayLoad from a dict
assets_list_pay_load_from_dict = AssetsListPayLoad.from_dict(assets_list_pay_load_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


