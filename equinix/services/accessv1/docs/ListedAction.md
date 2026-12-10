# ListedAction

A single action available on a service, including its identifier.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_aspect** | [**ServiceAspect**](ServiceAspect.md) |  | 
**rbac_permission** | [**RBACPermission**](RBACPermission.md) |  | [optional] 
**permission_codes** | [**Dict[str, ListedActionPermissionCodesValue]**](ListedActionPermissionCodesValue.md) |  | [optional] 
**attributes** | [**AttributeSet**](AttributeSet.md) | Identify the attributes which are included on this action. | [optional] 
**tags** | **Dict[str, str]** | Additional user-controlled data about this resource. | 
**action_id** | **str** | Id of an action, unique across all aspects of its service | 

## Example

```python
from equinix.services.accessv1.models.listed_action import ListedAction

# TODO update the JSON string below
json = "{}"
# create an instance of ListedAction from a JSON string
listed_action_instance = ListedAction.from_json(json)
# print the JSON string representation of the object
print(ListedAction.to_json())

# convert the object into a dict
listed_action_dict = listed_action_instance.to_dict()
# create an instance of ListedAction from a dict
listed_action_from_dict = ListedAction.from_dict(listed_action_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


