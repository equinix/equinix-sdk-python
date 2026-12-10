# IbxLocationCondition

A condition that limits permissible actions according to location, by Metro, IBX, or cage.   The values supplied in this condition are OR'd together: matching any one supplied attribute   is sufficient to allow the action.    Each condition is compared with the action's attribute; if the action doesn't   provide a value, the condition is compared with the target resource's attribute.   If neither source provides the attribute, that condition contributes no restriction.    Location values that broadly cover more specific ones are not accepted. For example:   - If metroCodes contains 'NY', then ibxIds must not contain 'NY5'     (since NY already includes all IBXs in New York)   - If ibxIds contains 'NY5', then cageIds must not contain 'NY5:ABC123'     (since NY5 already includes all cages in that IBX)

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**metro_codes** | **List[str]** |  | [optional] 
**ibx_ids** | **List[str]** |  | [optional] 
**cage_ids** | **List[str]** |  | [optional] 

## Example

```python
from equinix.services.accessv1.models.ibx_location_condition import IbxLocationCondition

# TODO update the JSON string below
json = "{}"
# create an instance of IbxLocationCondition from a JSON string
ibx_location_condition_instance = IbxLocationCondition.from_json(json)
# print the JSON string representation of the object
print(IbxLocationCondition.to_json())

# convert the object into a dict
ibx_location_condition_dict = ibx_location_condition_instance.to_dict()
# create an instance of IbxLocationCondition from a dict
ibx_location_condition_from_dict = IbxLocationCondition.from_dict(ibx_location_condition_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


