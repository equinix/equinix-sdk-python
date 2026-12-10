# TicketsCreateContactsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**registered_users** | **List[str]** | Username of a registered user. | 
**type** | [**ContactRequestNonRegisteredUserType**](ContactRequestNonRegisteredUserType.md) |  | [default to ContactRequestNonRegisteredUserType.TECHNICAL]
**first_name** | **str** | First name of the contact. | [optional] 
**last_name** | **str** | Last name of the contact. | [optional] 
**details** | [**List[ContactsRequestDetails]**](ContactsRequestDetails.md) | Communications Details. | 

## Example

```python
from equinix.services.ticketsv2.models.tickets_create_contacts_inner import TicketsCreateContactsInner

# TODO update the JSON string below
json = "{}"
# create an instance of TicketsCreateContactsInner from a JSON string
tickets_create_contacts_inner_instance = TicketsCreateContactsInner.from_json(json)
# print the JSON string representation of the object
print(TicketsCreateContactsInner.to_json())

# convert the object into a dict
tickets_create_contacts_inner_dict = tickets_create_contacts_inner_instance.to_dict()
# create an instance of TicketsCreateContactsInner from a dict
tickets_create_contacts_inner_from_dict = TicketsCreateContactsInner.from_dict(tickets_create_contacts_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


