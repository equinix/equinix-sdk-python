# InlinePermission

The PermissionSet defined by crossing the named resources with the named actions.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**resources** | [**InlinePermissionResources**](InlinePermissionResources.md) |  | 
**service_actions** | [**InlinePermissionServiceActions**](InlinePermissionServiceActions.md) |  | 
**condition** | **str** |  | [optional] 
**ibx_location_condition** | [**IbxLocationCondition**](IbxLocationCondition.md) |  | [optional] 

## Example

```python
from equinix.services.accessv1.models.inline_permission import InlinePermission

# TODO update the JSON string below
json = "{}"
# create an instance of InlinePermission from a JSON string
inline_permission_instance = InlinePermission.from_json(json)
# print the JSON string representation of the object
print(InlinePermission.to_json())

# convert the object into a dict
inline_permission_dict = inline_permission_instance.to_dict()
# create an instance of InlinePermission from a dict
inline_permission_from_dict = InlinePermission.from_dict(inline_permission_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


