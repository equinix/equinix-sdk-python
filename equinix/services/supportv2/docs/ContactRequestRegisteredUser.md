# ContactRequestRegisteredUser

Contact information of a registered user. Ensure that the user status of this contact is approved, active or locked.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**registered_users** | **List[str]** | Usernames of the registered users. A username may or may not be an email address. | 
**type** | [**TypeOfTheContact**](TypeOfTheContact.md) |  | 

## Example

```python
from equinix.services.supportv2.models.contact_request_registered_user import ContactRequestRegisteredUser

# TODO update the JSON string below
json = "{}"
# create an instance of ContactRequestRegisteredUser from a JSON string
contact_request_registered_user_instance = ContactRequestRegisteredUser.from_json(json)
# print the JSON string representation of the object
print(ContactRequestRegisteredUser.to_json())

# convert the object into a dict
contact_request_registered_user_dict = contact_request_registered_user_instance.to_dict()
# create an instance of ContactRequestRegisteredUser from a dict
contact_request_registered_user_from_dict = ContactRequestRegisteredUser.from_dict(contact_request_registered_user_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


