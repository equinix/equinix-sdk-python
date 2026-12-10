# ContactRequestRegisteredUserUpdate

Contact information of a registered user. Ensure that the user status of this contact is approved or active.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**registered_users** | **List[str]** | Username of registered user | 
**type** | [**ContactRequestRegisteredUserUpdateType**](ContactRequestRegisteredUserUpdateType.md) |  | 

## Example

```python
from equinix.services.workvisitsv2.models.contact_request_registered_user_update import ContactRequestRegisteredUserUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of ContactRequestRegisteredUserUpdate from a JSON string
contact_request_registered_user_update_instance = ContactRequestRegisteredUserUpdate.from_json(json)
# print the JSON string representation of the object
print(ContactRequestRegisteredUserUpdate.to_json())

# convert the object into a dict
contact_request_registered_user_update_dict = contact_request_registered_user_update_instance.to_dict()
# create an instance of ContactRequestRegisteredUserUpdate from a dict
contact_request_registered_user_update_from_dict = ContactRequestRegisteredUserUpdate.from_dict(contact_request_registered_user_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


