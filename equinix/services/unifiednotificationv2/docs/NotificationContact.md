# NotificationContact

Order notification contact.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**NotificationContactType**](NotificationContactType.md) |  | [optional] 
**first_name** | **str** | First name. | 
**last_name** | **str** | Last name. | 
**details** | [**List[ContactDetails]**](ContactDetails.md) |  | [optional] 

## Example

```python
from equinix.services.unifiednotificationv2.models.notification_contact import NotificationContact

# TODO update the JSON string below
json = "{}"
# create an instance of NotificationContact from a JSON string
notification_contact_instance = NotificationContact.from_json(json)
# print the JSON string representation of the object
print(NotificationContact.to_json())

# convert the object into a dict
notification_contact_dict = notification_contact_instance.to_dict()
# create an instance of NotificationContact from a dict
notification_contact_from_dict = NotificationContact.from_dict(notification_contact_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


