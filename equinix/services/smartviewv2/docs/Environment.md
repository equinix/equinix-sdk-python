# Environment

message data

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**stream_id** | **str** | unique message id | 
**ibx** | **str** | ibx | 
**asset** | [**EnvironmentAssetDetails**](EnvironmentAssetDetails.md) |  | 
**reading** | [**EnvironmentValueWithUnit**](EnvironmentValueWithUnit.md) |  | 
**tag** | [**EnvironmentTagDetails**](EnvironmentTagDetails.md) |  | 
**reading_time** | **str** | message reading time | [optional] 
**data_quality** | **str** | data quality - Good | Bad | Uncertain | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.environment import Environment

# TODO update the JSON string below
json = "{}"
# create an instance of Environment from a JSON string
environment_instance = Environment.from_json(json)
# print the JSON string representation of the object
print(Environment.to_json())

# convert the object into a dict
environment_dict = environment_instance.to_dict()
# create an instance of Environment from a dict
environment_from_dict = Environment.from_dict(environment_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


