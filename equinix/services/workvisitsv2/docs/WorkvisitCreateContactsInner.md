# WorkvisitCreateContactsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**registered_users** | **List[str]** | Username of a registered user. | 
**type** | [**ContactRequestNonRegisteredUserAllOfType**](ContactRequestNonRegisteredUserAllOfType.md) |  | [default to ContactRequestNonRegisteredUserAllOfType.TECHNICAL]
**availability** | [**ContactRequestRegisteredUserAllOfAvailability**](ContactRequestRegisteredUserAllOfAvailability.md) |  | [optional] [default to ContactRequestRegisteredUserAllOfAvailability.ANYTIME]
**timezone** | [**TIMEZONELIST**](TIMEZONELIST.md) |  | [optional] 
**first_name** | **str** | First name of the contact. | 
**last_name** | **str** | Last name of the contact. | 
**details** | [**List[ContactsRequestDetails]**](ContactsRequestDetails.md) | Reference of the related party, could be a party reference or a party role reference | [optional] 

## Example

```python
from equinix.services.workvisitsv2.models.workvisit_create_contacts_inner import WorkvisitCreateContactsInner

# TODO update the JSON string below
json = "{}"
# create an instance of WorkvisitCreateContactsInner from a JSON string
workvisit_create_contacts_inner_instance = WorkvisitCreateContactsInner.from_json(json)
# print the JSON string representation of the object
print(WorkvisitCreateContactsInner.to_json())

# convert the object into a dict
workvisit_create_contacts_inner_dict = workvisit_create_contacts_inner_instance.to_dict()
# create an instance of WorkvisitCreateContactsInner from a dict
workvisit_create_contacts_inner_from_dict = WorkvisitCreateContactsInner.from_dict(workvisit_create_contacts_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


