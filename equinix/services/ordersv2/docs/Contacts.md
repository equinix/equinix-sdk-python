# Contacts

Contact information.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**registered_user** | **str** | Username of a registered user. | [optional] 
**first_name** | **str** | First name of the contact. | [optional] 
**last_name** | **str** | Last name of the contact. | [optional] 
**type** | [**ContactsType**](ContactsType.md) |  | [optional] 
**availability** | [**ContactsAvailability**](ContactsAvailability.md) |  | [optional] [default to ContactsAvailability.ANYTIME]
**timezone** | [**TIMEZONELIST**](TIMEZONELIST.md) |  | [optional] 
**details** | [**List[ContactsDetails]**](ContactsDetails.md) | Reference of the related party, could be a party reference or a party role reference | [optional] 

## Example

```python
from equinix.services.ordersv2.models.contacts import Contacts

# TODO update the JSON string below
json = "{}"
# create an instance of Contacts from a JSON string
contacts_instance = Contacts.from_json(json)
# print the JSON string representation of the object
print(Contacts.to_json())

# convert the object into a dict
contacts_dict = contacts_instance.to_dict()
# create an instance of Contacts from a dict
contacts_from_dict = Contacts.from_dict(contacts_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


