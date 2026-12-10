# Cabinets


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | [**CabinetsName**](CabinetsName.md) |  | [optional] 
**type** | **str** |  | [optional] 
**circuits** | [**List[Circuits]**](Circuits.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.cabinets import Cabinets

# TODO update the JSON string below
json = "{}"
# create an instance of Cabinets from a JSON string
cabinets_instance = Cabinets.from_json(json)
# print the JSON string representation of the object
print(Cabinets.to_json())

# convert the object into a dict
cabinets_dict = cabinets_instance.to_dict()
# create an instance of Cabinets from a dict
cabinets_from_dict = Cabinets.from_dict(cabinets_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


