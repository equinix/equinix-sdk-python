# ListedActionPermissionCodesValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**requires_all** | **bool** | True indicates that the action is only allowed when the user has been unconditionally granted the permission code at the top-level of the asset hierarchy | [optional] 

## Example

```python
from equinix.services.accessv1.models.listed_action_permission_codes_value import ListedActionPermissionCodesValue

# TODO update the JSON string below
json = "{}"
# create an instance of ListedActionPermissionCodesValue from a JSON string
listed_action_permission_codes_value_instance = ListedActionPermissionCodesValue.from_json(json)
# print the JSON string representation of the object
print(ListedActionPermissionCodesValue.to_json())

# convert the object into a dict
listed_action_permission_codes_value_dict = listed_action_permission_codes_value_instance.to_dict()
# create an instance of ListedActionPermissionCodesValue from a dict
listed_action_permission_codes_value_from_dict = ListedActionPermissionCodesValue.from_dict(listed_action_permission_codes_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


