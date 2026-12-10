# TrendingEnvironmentData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pay_load** | [**TrendingEnvironmentDataPayLoad**](TrendingEnvironmentDataPayLoad.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.trending_environment_data import TrendingEnvironmentData

# TODO update the JSON string below
json = "{}"
# create an instance of TrendingEnvironmentData from a JSON string
trending_environment_data_instance = TrendingEnvironmentData.from_json(json)
# print the JSON string representation of the object
print(TrendingEnvironmentData.to_json())

# convert the object into a dict
trending_environment_data_dict = trending_environment_data_instance.to_dict()
# create an instance of TrendingEnvironmentData from a dict
trending_environment_data_from_dict = TrendingEnvironmentData.from_dict(trending_environment_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


