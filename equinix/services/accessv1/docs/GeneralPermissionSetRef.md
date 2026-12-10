# GeneralPermissionSetRef

A reference to a permission set, with optional conditions.    Accepts a PermissionSetId (\"permissionset:...\"), ManagedPermissionSetId    (\"managedset:...\"), or a local permission-set ERN with resource-type    PermissionSet or ManagedPermissionSet. Foreign permission-set ERNs are    not supported; use ForeignAccessPolicyRef instead.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**permission_set** | [**GeneralPermissionSetRefPermissionSet**](GeneralPermissionSetRefPermissionSet.md) |  | 
**condition** | **str** |  | [optional] 
**ibx_location_condition** | [**IbxLocationCondition**](IbxLocationCondition.md) |  | [optional] 

## Example

```python
from equinix.services.accessv1.models.general_permission_set_ref import GeneralPermissionSetRef

# TODO update the JSON string below
json = "{}"
# create an instance of GeneralPermissionSetRef from a JSON string
general_permission_set_ref_instance = GeneralPermissionSetRef.from_json(json)
# print the JSON string representation of the object
print(GeneralPermissionSetRef.to_json())

# convert the object into a dict
general_permission_set_ref_dict = general_permission_set_ref_instance.to_dict()
# create an instance of GeneralPermissionSetRef from a dict
general_permission_set_ref_from_dict = GeneralPermissionSetRef.from_dict(general_permission_set_ref_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


