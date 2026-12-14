# UserRectSetInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**foreign_access_policy** | **str** | Equinix resource name, a universally unique identifier for a resource across all clouds, regions, and   services. Formatted as   \&quot;ern:&amp;lt;cloudId&amp;gt;:&amp;lt;serviceId&amp;gt;:&amp;lt;regionId&amp;gt;:&amp;lt;projectId&amp;gt;:&amp;lt;resourceType&amp;gt;:&amp;lt;resourceId&amp;gt;\&quot;. | 
**condition** | **str** |  | [optional] 
**ibx_location_condition** | [**IbxLocationCondition**](IbxLocationCondition.md) |  | [optional] 
**permission_set** | [**GeneralPermissionSetRefPermissionSet**](GeneralPermissionSetRefPermissionSet.md) |  | 
**resources** | [**InlinePermissionResources**](InlinePermissionResources.md) |  | 
**service_actions** | [**InlinePermissionServiceActions**](InlinePermissionServiceActions.md) |  | 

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


