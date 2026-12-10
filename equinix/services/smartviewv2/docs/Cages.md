# Cages


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Cage Unique Space Id | [optional] 
**type** | **str** | type of the asset | [optional] 
**cabinets** | [**List[Cabinets]**](Cabinets.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.cages import Cages

# TODO update the JSON string below
json = "{}"
# create an instance of Cages from a JSON string
cages_instance = Cages.from_json(json)
# print the JSON string representation of the object
print(Cages.to_json())

# convert the object into a dict
cages_dict = cages_instance.to_dict()
# create an instance of Cages from a dict
cages_from_dict = Cages.from_dict(cages_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


