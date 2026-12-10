# EnvironmentDataResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pay_load** | [**EnvironmentDataResponsePayLoad**](EnvironmentDataResponsePayLoad.md) |  | [optional] 
**status** | [**EnvironmentDataResponseStatus**](EnvironmentDataResponseStatus.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.environment_data_response import EnvironmentDataResponse

# TODO update the JSON string below
json = "{}"
# create an instance of EnvironmentDataResponse from a JSON string
environment_data_response_instance = EnvironmentDataResponse.from_json(json)
# print the JSON string representation of the object
print(EnvironmentDataResponse.to_json())

# convert the object into a dict
environment_data_response_dict = environment_data_response_instance.to_dict()
# create an instance of EnvironmentDataResponse from a dict
environment_data_response_from_dict = EnvironmentDataResponse.from_dict(environment_data_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


