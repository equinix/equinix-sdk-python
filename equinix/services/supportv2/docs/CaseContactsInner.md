# CaseContactsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**registered_users** | **List[str]** | Usernames of the registered users. A username may or may not be an email address. | 
**type** | [**TypeOfTheContact**](TypeOfTheContact.md) |  | 
**first_name** | **str** | Given name of the person Equinix should contact regarding the case. | [optional] 
**last_name** | **str** | Last name of the person Equinix should contact regarding the case. | [optional] 
**details** | [**List[ContactsRequestDetails]**](ContactsRequestDetails.md) | Reference of the related party, could be a party reference or a party role reference. | 

## Example

```python
from equinix.services.supportv2.models.case_contacts_inner import CaseContactsInner

# TODO update the JSON string below
json = "{}"
# create an instance of CaseContactsInner from a JSON string
case_contacts_inner_instance = CaseContactsInner.from_json(json)
# print the JSON string representation of the object
print(CaseContactsInner.to_json())

# convert the object into a dict
case_contacts_inner_dict = case_contacts_inner_instance.to_dict()
# create an instance of CaseContactsInner from a dict
case_contacts_inner_from_dict = CaseContactsInner.from_dict(case_contacts_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


