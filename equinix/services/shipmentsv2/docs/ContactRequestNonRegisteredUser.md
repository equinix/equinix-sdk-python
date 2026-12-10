# ContactRequestNonRegisteredUser

Contact information of a non-registered contact, including contact details.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**first_name** | **str** | First name of the contact. | 
**last_name** | **str** | Last name of the contact. | 
**type** | [**ContactRequestNonRegisteredUserType**](ContactRequestNonRegisteredUserType.md) |  | [default to ContactRequestNonRegisteredUserType.TECHNICAL]
**availability** | [**ContactRequestNonRegisteredUserAvailability**](ContactRequestNonRegisteredUserAvailability.md) |  | [optional] [default to ContactRequestNonRegisteredUserAvailability.WORK_HOURS]
**timezone** | [**Timezone**](Timezone.md) |  | [optional] 
**details** | [**List[ContactsRequestDetails]**](ContactsRequestDetails.md) | Reference of the related party, could be a party reference or a party role reference | 

## Example

```python
from equinix.services.shipmentsv2.models.contact_request_non_registered_user import ContactRequestNonRegisteredUser

# TODO update the JSON string below
json = "{}"
# create an instance of ContactRequestNonRegisteredUser from a JSON string
contact_request_non_registered_user_instance = ContactRequestNonRegisteredUser.from_json(json)
# print the JSON string representation of the object
print(ContactRequestNonRegisteredUser.to_json())

# convert the object into a dict
contact_request_non_registered_user_dict = contact_request_non_registered_user_instance.to_dict()
# create an instance of ContactRequestNonRegisteredUser from a dict
contact_request_non_registered_user_from_dict = ContactRequestNonRegisteredUser.from_dict(contact_request_non_registered_user_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


