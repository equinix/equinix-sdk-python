# UserRectSetInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**resources** | [**InlinePermissionResources**](InlinePermissionResources.md) |  | 
**service_actions** | [**InlinePermissionServiceActions**](InlinePermissionServiceActions.md) |  | 
**condition** | **str** |  | [optional] 
**ibx_location_condition** | [**IbxLocationCondition**](IbxLocationCondition.md) |  | [optional] 
**foreign_access_policy** | **str** |  | 
**permission_set** | [**GeneralPermissionSetRefPermissionSet**](GeneralPermissionSetRefPermissionSet.md) |  | 

## Example

```python
from equinix.services.accessv1.models.user_rect_set_inner import UserRectSetInner

# TODO update the JSON string below
json = "{}"
# create an instance of UserRectSetInner from a JSON string
user_rect_set_inner_instance = UserRectSetInner.from_json(json)
# print the JSON string representation of the object
print(UserRectSetInner.to_json())

# convert the object into a dict
user_rect_set_inner_dict = user_rect_set_inner_instance.to_dict()
# create an instance of UserRectSetInner from a dict
user_rect_set_inner_from_dict = UserRectSetInner.from_dict(user_rect_set_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


