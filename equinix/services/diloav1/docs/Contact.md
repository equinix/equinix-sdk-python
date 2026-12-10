# Contact

Contact interface

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**ContactType**](ContactType.md) |  | 
**registered_user** | **str** | Registered user identified by contactId, userId, or userKey. If a registered user is specified, you don&#39;t have to provide first name and last name information. | [optional] 
**first_name** | **str** | Contact person&#39;s first name. Required if registeredUser isn&#39;t provided. | [optional] 
**last_name** | **str** | Contact person&#39;s last name. Required if registeredUser isn&#39;t provided. | [optional] 
**timezone** | **str** | Contact Timezone | [optional] 
**availability** | [**ContactAvailability**](ContactAvailability.md) |  | [optional] 
**details** | [**List[ContactDetails]**](ContactDetails.md) | Means of contact. | 

## Example

```python
from equinix.services.diloav1.models.contact import Contact

# TODO update the JSON string below
json = "{}"
# create an instance of Contact from a JSON string
contact_instance = Contact.from_json(json)
# print the JSON string representation of the object
print(Contact.to_json())

# convert the object into a dict
contact_dict = contact_instance.to_dict()
# create an instance of Contact from a dict
contact_from_dict = Contact.from_dict(contact_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


