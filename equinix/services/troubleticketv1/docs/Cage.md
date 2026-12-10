# Cage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cage** | **str** | Cage or Suite | 
**cage_types** | **List[str]** | Cage Types | [optional] 
**accounts** | [**List[Account]**](Account.md) | List of Accounts | [optional] 

## Example

```python
from equinix.services.troubleticketv1.models.cage import Cage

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


