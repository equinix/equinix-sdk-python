# RegisteredUser

Contact information of a registered user. Ensure that the user status of this contact is approved or active.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**registered_users** | **List[str]** | Username of a registered user. | 

## Example

```python
from equinix.services.workvisitsv2.models.registered_user import RegisteredUser

# TODO update the JSON string below
json = "{}"
# create an instance of RegisteredUser from a JSON string
registered_user_instance = RegisteredUser.from_json(json)
# print the JSON string representation of the object
print(RegisteredUser.to_json())

# convert the object into a dict
registered_user_dict = registered_user_instance.to_dict()
# create an instance of RegisteredUser from a dict
registered_user_from_dict = RegisteredUser.from_dict(registered_user_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


