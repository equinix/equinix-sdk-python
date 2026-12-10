# AcCircuitConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**voltage** | **int** | Voltage numerical value | 
**sold_amperage** | **float** | Amperage Numerical Value | 
**phase** | [**Phase**](Phase.md) |  | 
**receptacle** | **str** | Receptacle type | 

## Example

```python
from equinix.services.securecabinetv1.models.ac_circuit_config import AcCircuitConfig

# TODO update the JSON string below
json = "{}"
# create an instance of AcCircuitConfig from a JSON string
ac_circuit_config_instance = AcCircuitConfig.from_json(json)
# print the JSON string representation of the object
print(AcCircuitConfig.to_json())

# convert the object into a dict
ac_circuit_config_dict = ac_circuit_config_instance.to_dict()
# create an instance of AcCircuitConfig from a dict
ac_circuit_config_from_dict = AcCircuitConfig.from_dict(ac_circuit_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


