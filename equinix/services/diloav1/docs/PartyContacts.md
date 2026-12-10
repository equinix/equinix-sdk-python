# PartyContacts

Party contacts

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**contacts** | [**List[Contact]**](Contact.md) | Organization contact information. | 

## Example

```python
from equinix.services.diloav1.models.party_contacts import PartyContacts

# TODO update the JSON string below
json = "{}"
# create an instance of PartyContacts from a JSON string
party_contacts_instance = PartyContacts.from_json(json)
# print the JSON string representation of the object
print(PartyContacts.to_json())

# convert the object into a dict
party_contacts_dict = party_contacts_instance.to_dict()
# create an instance of PartyContacts from a dict
party_contacts_from_dict = PartyContacts.from_dict(party_contacts_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


