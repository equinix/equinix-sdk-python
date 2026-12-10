# PowerDataErrorStatus


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**ErrorStatusType**](ErrorStatusType.md) |  | [optional] 
**statuscode** | **float** | [1000|3001|3002|3003|4000] are the possible status codes | [optional] 
**msg** | **str** | [Ok|Permission Denied|Invalid Account number|Invalid IBX|Invalid LevelType|Invalid LevelValue|Invalid Interval|Invalid From/To Date|INVALID_SESSION|INVALID_SESSION_IBX|INTERNAL_ERROR] are the possible messages | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.power_data_error_status import PowerDataErrorStatus

# TODO update the JSON string below
json = "{}"
# create an instance of PowerDataErrorStatus from a JSON string
power_data_error_status_instance = PowerDataErrorStatus.from_json(json)
# print the JSON string representation of the object
print(PowerDataErrorStatus.to_json())

# convert the object into a dict
power_data_error_status_dict = power_data_error_status_instance.to_dict()
# create an instance of PowerDataErrorStatus from a dict
power_data_error_status_from_dict = PowerDataErrorStatus.from_dict(power_data_error_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


