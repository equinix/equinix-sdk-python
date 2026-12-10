# PowerData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pay_load** | [**PowerDataPayLoad**](PowerDataPayLoad.md) |  | [optional] 
**status** | [**AssetDetailsGetResponseStatus**](AssetDetailsGetResponseStatus.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.power_data import PowerData

# TODO update the JSON string below
json = "{}"
# create an instance of PowerData from a JSON string
power_data_instance = PowerData.from_json(json)
# print the JSON string representation of the object
print(PowerData.to_json())

# convert the object into a dict
power_data_dict = power_data_instance.to_dict()
# create an instance of PowerData from a dict
power_data_from_dict = PowerData.from_dict(power_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


