# PowerDataResponseIBXPayLoad


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[PowerDataIBX]**](PowerDataIBX.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.power_data_response_ibx_pay_load import PowerDataResponseIBXPayLoad

# TODO update the JSON string below
json = "{}"
# create an instance of PowerDataResponseIBXPayLoad from a JSON string
power_data_response_ibx_pay_load_instance = PowerDataResponseIBXPayLoad.from_json(json)
# print the JSON string representation of the object
print(PowerDataResponseIBXPayLoad.to_json())

# convert the object into a dict
power_data_response_ibx_pay_load_dict = power_data_response_ibx_pay_load_instance.to_dict()
# create an instance of PowerDataResponseIBXPayLoad from a dict
power_data_response_ibx_pay_load_from_dict = PowerDataResponseIBXPayLoad.from_dict(power_data_response_ibx_pay_load_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


