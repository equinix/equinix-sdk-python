# ShipmentCreateContactsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**registered_users** | **List[str]** | Username of a registered user. | 
**availability** | [**ContactRequestNonRegisteredUserAvailability**](ContactRequestNonRegisteredUserAvailability.md) |  | [optional] [default to ContactRequestNonRegisteredUserAvailability.WORK_HOURS]
**timezone** | [**Timezone**](Timezone.md) |  | [optional] 
**type** | [**ContactRequestNonRegisteredUserType**](ContactRequestNonRegisteredUserType.md) |  | [default to ContactRequestNonRegisteredUserType.TECHNICAL]
**first_name** | **str** | First name of the contact. | 
**last_name** | **str** | Last name of the contact. | 
**details** | [**List[ContactsRequestDetails]**](ContactsRequestDetails.md) | Reference of the related party, could be a party reference or a party role reference | 

## Example

```python
from equinix.services.shipmentsv2.models.shipment_create_contacts_inner import ShipmentCreateContactsInner

# TODO update the JSON string below
json = "{}"
# create an instance of ShipmentCreateContactsInner from a JSON string
shipment_create_contacts_inner_instance = ShipmentCreateContactsInner.from_json(json)
# print the JSON string representation of the object
print(ShipmentCreateContactsInner.to_json())

# convert the object into a dict
shipment_create_contacts_inner_dict = shipment_create_contacts_inner_instance.to_dict()
# create an instance of ShipmentCreateContactsInner from a dict
shipment_create_contacts_inner_from_dict = ShipmentCreateContactsInner.from_dict(shipment_create_contacts_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


