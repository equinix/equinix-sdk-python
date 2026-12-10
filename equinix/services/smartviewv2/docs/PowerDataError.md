# PowerDataError


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pay_load** | **object** |  | [optional] 
**status** | [**PowerDataErrorStatus**](PowerDataErrorStatus.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.power_data_error import PowerDataError

# TODO update the JSON string below
json = "{}"
# create an instance of PowerDataError from a JSON string
power_data_error_instance = PowerDataError.from_json(json)
# print the JSON string representation of the object
print(PowerDataError.to_json())

# convert the object into a dict
power_data_error_dict = power_data_error_instance.to_dict()
# create an instance of PowerDataError from a dict
power_data_error_from_dict = PowerDataError.from_dict(power_data_error_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


