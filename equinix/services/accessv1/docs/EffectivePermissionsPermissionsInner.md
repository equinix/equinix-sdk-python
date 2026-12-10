# EffectivePermissionsPermissionsInner

The caller has permission to perform any of the given actions. The resources field, when present, indicates that the actions apply only to the referenced resources (or any *except* the referenced resources). The condition field, when present, indicates that the actions apply only when the condition is true.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**actions** | **List[str]** | A set of actions the caller is permitted to perform. | 
**resources** | [**EffectivePermissionsPermissionsInnerResources**](EffectivePermissionsPermissionsInnerResources.md) |  | [optional] 
**metro_codes** | [**EffectivePermissionsPermissionsInnerMetroCodes**](EffectivePermissionsPermissionsInnerMetroCodes.md) |  | [optional] 
**ibx_ids** | [**EffectivePermissionsPermissionsInnerIbxIds**](EffectivePermissionsPermissionsInnerIbxIds.md) |  | [optional] 
**cage_ids** | [**EffectivePermissionsPermissionsInnerCageIds**](EffectivePermissionsPermissionsInnerCageIds.md) |  | [optional] 
**condition** | **str** | A Cedar policy language expression that must be true for the actions to be performed. | [optional] 

## Example

```python
from equinix.services.accessv1.models.effective_permissions_permissions_inner import EffectivePermissionsPermissionsInner

# TODO update the JSON string below
json = "{}"
# create an instance of EffectivePermissionsPermissionsInner from a JSON string
effective_permissions_permissions_inner_instance = EffectivePermissionsPermissionsInner.from_json(json)
# print the JSON string representation of the object
print(EffectivePermissionsPermissionsInner.to_json())

# convert the object into a dict
effective_permissions_permissions_inner_dict = effective_permissions_permissions_inner_instance.to_dict()
# create an instance of EffectivePermissionsPermissionsInner from a dict
effective_permissions_permissions_inner_from_dict = EffectivePermissionsPermissionsInner.from_dict(effective_permissions_permissions_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


