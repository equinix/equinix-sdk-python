# CircuitsMapWithCage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | [**CircuitsMapWithCageName**](CircuitsMapWithCageName.md) |  | [optional] 
**type** | [**CircuitsType**](CircuitsType.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.circuits_map_with_cage import CircuitsMapWithCage

# TODO update the JSON string below
json = "{}"
# create an instance of CircuitsMapWithCage from a JSON string
circuits_map_with_cage_instance = CircuitsMapWithCage.from_json(json)
# print the JSON string representation of the object
print(CircuitsMapWithCage.to_json())

# convert the object into a dict
circuits_map_with_cage_dict = circuits_map_with_cage_instance.to_dict()
# create an instance of CircuitsMapWithCage from a dict
circuits_map_with_cage_from_dict = CircuitsMapWithCage.from_dict(circuits_map_with_cage_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


