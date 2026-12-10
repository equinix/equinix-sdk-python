# Circuits


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | [**CircuitsName**](CircuitsName.md) |  | [optional] 
**type** | [**CircuitsType**](CircuitsType.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.circuits import Circuits

# TODO update the JSON string below
json = "{}"
# create an instance of Circuits from a JSON string
circuits_instance = Circuits.from_json(json)
# print the JSON string representation of the object
print(Circuits.to_json())

# convert the object into a dict
circuits_dict = circuits_instance.to_dict()
# create an instance of Circuits from a dict
circuits_from_dict = Circuits.from_dict(circuits_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


