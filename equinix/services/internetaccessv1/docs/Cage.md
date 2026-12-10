# Cage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**space_id** | **str** |  | 
**number** | **str** |  | 
**cabinets_count** | **int** |  | 
**location** | [**Location**](Location.md) |  | 
**account** | [**SecureCageAccount**](SecureCageAccount.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.cage import Cage

# TODO update the JSON string below
json = "{}"
# create an instance of Cage from a JSON string
cage_instance = Cage.from_json(json)
# print the JSON string representation of the object
print(Cage.to_json())

# convert the object into a dict
cage_dict = cage_instance.to_dict()
# create an instance of Cage from a dict
cage_from_dict = Cage.from_dict(cage_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


