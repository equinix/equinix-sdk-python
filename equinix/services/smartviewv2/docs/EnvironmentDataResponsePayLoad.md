# EnvironmentDataResponsePayLoad


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total_count** | **int** | total number of data values | [optional] 
**data** | [**List[EnvironmentDataForArray]**](EnvironmentDataForArray.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.environment_data_response_pay_load import EnvironmentDataResponsePayLoad

# TODO update the JSON string below
json = "{}"
# create an instance of EnvironmentDataResponsePayLoad from a JSON string
environment_data_response_pay_load_instance = EnvironmentDataResponsePayLoad.from_json(json)
# print the JSON string representation of the object
print(EnvironmentDataResponsePayLoad.to_json())

# convert the object into a dict
environment_data_response_pay_load_dict = environment_data_response_pay_load_instance.to_dict()
# create an instance of EnvironmentDataResponsePayLoad from a dict
environment_data_response_pay_load_from_dict = EnvironmentDataResponsePayLoad.from_dict(environment_data_response_pay_load_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


