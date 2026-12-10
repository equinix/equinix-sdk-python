# EnvironmentData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pay_load** | [**EnvironmentDataPayLoad**](EnvironmentDataPayLoad.md) |  | [optional] 
**status** | [**EnvironmentDataResponseStatus**](EnvironmentDataResponseStatus.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.environment_data import EnvironmentData

# TODO update the JSON string below
json = "{}"
# create an instance of EnvironmentData from a JSON string
environment_data_instance = EnvironmentData.from_json(json)
# print the JSON string representation of the object
print(EnvironmentData.to_json())

# convert the object into a dict
environment_data_dict = environment_data_instance.to_dict()
# create an instance of EnvironmentData from a dict
environment_data_from_dict = EnvironmentData.from_dict(environment_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


