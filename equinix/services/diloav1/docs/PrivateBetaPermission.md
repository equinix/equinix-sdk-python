# PrivateBetaPermission

Private beta permission

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**private_beta_tests** | **bool** | Defines if the user is allowed to use application in the private beta phase. | [optional] 

## Example

```python
from equinix.services.diloav1.models.private_beta_permission import PrivateBetaPermission

# TODO update the JSON string below
json = "{}"
# create an instance of PrivateBetaPermission from a JSON string
private_beta_permission_instance = PrivateBetaPermission.from_json(json)
# print the JSON string representation of the object
print(PrivateBetaPermission.to_json())

# convert the object into a dict
private_beta_permission_dict = private_beta_permission_instance.to_dict()
# create an instance of PrivateBetaPermission from a dict
private_beta_permission_from_dict = PrivateBetaPermission.from_dict(private_beta_permission_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


