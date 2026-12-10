# Layer1CreateContactsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**registered_users** | **List[str]** | Username of a registered user. | 
**availability** | [**ContactRequestRegisteredUserAvailability**](ContactRequestRegisteredUserAvailability.md) |  | [optional] [default to ContactRequestRegisteredUserAvailability.ANYTIME]
**timezone** | [**TIMEZONELIST**](TIMEZONELIST.md) |  | [optional] 
**type** | [**ContactRequestNonRegisteredUserType**](ContactRequestNonRegisteredUserType.md) |  | [default to ContactRequestNonRegisteredUserType.TECHNICAL]
**first_name** | **str** | First name of the contact. | 
**last_name** | **str** | Last name of the contact. | 
**details** | [**List[ContactsRequestDetails]**](ContactsRequestDetails.md) | Reference of the related party, could be a party reference or a party role reference | 

## Example

```python
from equinix.services.crossconnectsv2.models.layer1_create_contacts_inner import Layer1CreateContactsInner

# TODO update the JSON string below
json = "{}"
# create an instance of Layer1CreateContactsInner from a JSON string
layer1_create_contacts_inner_instance = Layer1CreateContactsInner.from_json(json)
# print the JSON string representation of the object
print(Layer1CreateContactsInner.to_json())

# convert the object into a dict
layer1_create_contacts_inner_dict = layer1_create_contacts_inner_instance.to_dict()
# create an instance of Layer1CreateContactsInner from a dict
layer1_create_contacts_inner_from_dict = Layer1CreateContactsInner.from_dict(layer1_create_contacts_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


