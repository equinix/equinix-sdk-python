# ManagedPermissionSetRef

A reference to a managed permission set, with optional conditions.    This is the only permission entry form allowed in principal policies.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**permission_set** | **str** | Uniquely identifies a managed permission set globally. | 
**condition** | **str** |  | [optional] 
**ibx_location_condition** | [**IbxLocationCondition**](IbxLocationCondition.md) |  | [optional] 

## Example

```python
from equinix.services.accessv1.models.managed_permission_set_ref import ManagedPermissionSetRef

# TODO update the JSON string below
json = "{}"
# create an instance of ManagedPermissionSetRef from a JSON string
managed_permission_set_ref_instance = ManagedPermissionSetRef.from_json(json)
# print the JSON string representation of the object
print(ManagedPermissionSetRef.to_json())

# convert the object into a dict
managed_permission_set_ref_dict = managed_permission_set_ref_instance.to_dict()
# create an instance of ManagedPermissionSetRef from a dict
managed_permission_set_ref_from_dict = ManagedPermissionSetRef.from_dict(managed_permission_set_ref_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


