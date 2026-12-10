# ContactsDetails

Contact information.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**ContactsDetailsType**](ContactsDetailsType.md) |  | [optional] 
**value** | **str** | Unique identifier of a related party (eg, Phone Number, email address) | [optional] 

## Example

```python
from equinix.services.quotesv2.models.contacts_details import ContactsDetails

# TODO update the JSON string below
json = "{}"
# create an instance of ContactsDetails from a JSON string
contacts_details_instance = ContactsDetails.from_json(json)
# print the JSON string representation of the object
print(ContactsDetails.to_json())

# convert the object into a dict
contacts_details_dict = contacts_details_instance.to_dict()
# create an instance of ContactsDetails from a dict
contacts_details_from_dict = ContactsDetails.from_dict(contacts_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


