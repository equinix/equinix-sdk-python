# PowerDataResponseIBX


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pay_load** | [**PowerDataResponseIBXPayLoad**](PowerDataResponseIBXPayLoad.md) |  | [optional] 
**status** | [**AssetDetailsGetResponseStatus**](AssetDetailsGetResponseStatus.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.power_data_response_ibx import PowerDataResponseIBX

# TODO update the JSON string below
json = "{}"
# create an instance of PowerDataResponseIBX from a JSON string
power_data_response_ibx_instance = PowerDataResponseIBX.from_json(json)
# print the JSON string representation of the object
print(PowerDataResponseIBX.to_json())

# convert the object into a dict
power_data_response_ibx_dict = power_data_response_ibx_instance.to_dict()
# create an instance of PowerDataResponseIBX from a dict
power_data_response_ibx_from_dict = PowerDataResponseIBX.from_dict(power_data_response_ibx_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


