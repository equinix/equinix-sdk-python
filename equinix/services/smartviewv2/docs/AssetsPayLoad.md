# AssetsPayLoad


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total_count** | **int** |  | [optional] 
**assets_list** | [**List[AssetsArray]**](AssetsArray.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.assets_pay_load import AssetsPayLoad

# TODO update the JSON string below
json = "{}"
# create an instance of AssetsPayLoad from a JSON string
assets_pay_load_instance = AssetsPayLoad.from_json(json)
# print the JSON string representation of the object
print(AssetsPayLoad.to_json())

# convert the object into a dict
assets_pay_load_dict = assets_pay_load_instance.to_dict()
# create an instance of AssetsPayLoad from a dict
assets_pay_load_from_dict = AssetsPayLoad.from_dict(assets_pay_load_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


