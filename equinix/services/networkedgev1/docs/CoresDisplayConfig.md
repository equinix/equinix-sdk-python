# CoresDisplayConfig

Core configuration details

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**core** | **int** | Number of cores. | [optional] 
**memory** | **int** | The amount of memory. | [optional] 
**unit** | **str** | The unit of memory. | [optional] 
**tier** | **int** | Tier is only relevant for Cisco8000V devices. | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.cores_display_config import CoresDisplayConfig

# TODO update the JSON string below
json = "{}"
# create an instance of CoresDisplayConfig from a JSON string
cores_display_config_instance = CoresDisplayConfig.from_json(json)
# print the JSON string representation of the object
print(CoresDisplayConfig.to_json())

# convert the object into a dict
cores_display_config_dict = cores_display_config_instance.to_dict()
# create an instance of CoresDisplayConfig from a dict
cores_display_config_from_dict = CoresDisplayConfig.from_dict(cores_display_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


