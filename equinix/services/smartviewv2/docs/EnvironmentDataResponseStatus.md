# EnvironmentDataResponseStatus


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**EnvironmentDataResponseStatusType**](EnvironmentDataResponseStatusType.md) |  | [optional] 
**statuscode** | **float** | [1000|3001|3002|3003|3004|3005|4000|5000|6001] are the possible status codes | [optional] 
**msg** | **str** | [Ok|Invalid Level Type|Invalid Level Value|Invalid Account Details Or User is not Entitled|User Preference is not set as expected in the account|Invalid IBX|Invalid Account number|User is not entitled to the ibx|INVALID_SESSION|INVALID_SESSION_IBX|INTERNAL_ERROR|NO_DATA|UNAUTHORISZED_ACCESS] are the possible messages | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.environment_data_response_status import EnvironmentDataResponseStatus

# TODO update the JSON string below
json = "{}"
# create an instance of EnvironmentDataResponseStatus from a JSON string
environment_data_response_status_instance = EnvironmentDataResponseStatus.from_json(json)
# print the JSON string representation of the object
print(EnvironmentDataResponseStatus.to_json())

# convert the object into a dict
environment_data_response_status_dict = environment_data_response_status_instance.to_dict()
# create an instance of EnvironmentDataResponseStatus from a dict
environment_data_response_status_from_dict = EnvironmentDataResponseStatus.from_dict(environment_data_response_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


