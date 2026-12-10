# Tickets

A ticket is a record of an issue in a ticket management system.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**category** | **str** | Tickets Category. | [optional] 
**sub_category** | **str** | Tickets Sub Category. | [optional] 
**description** | **str** | Description of the trouble or issue. | [optional] 
**primary_id** | **str** | Primary reference identifier associated with the troubled asset, such as cage identifier. | [optional] 
**occurred_date_time** | **datetime** | Date and time the issue occurred. | [optional] 
**id** | **str** | Unique identifier of the ticket. | [optional] 
**secondary_id** | **str** | Secondary reference identifier associated with the troubled asset. | [optional] 
**customer_reference_id** | **str** | Customer Reference Number / External Reference Number. | [optional] 
**resolution_date_time** | **datetime** | The resolution date and time | [optional] 
**resolutions** | [**List[Resolutions]**](Resolutions.md) | Resolution Details. | [optional] 
**status** | [**TicketsStatus**](TicketsStatus.md) |  | [optional] 
**details** | [**TicketsDetails**](TicketsDetails.md) |  | [optional] 
**notes** | [**List[Note]**](Note.md) | The note(s) that are associated to the ticket. | [optional] 
**attachments** | [**List[Attachment]**](Attachment.md) | File(s) attached to the ticket | [optional] 
**contacts** | [**List[Contacts]**](Contacts.md) | List of persons who will be contacted for this ticket. | [optional] 

## Example

```python
from equinix.services.ticketsv2.models.tickets import Tickets

# TODO update the JSON string below
json = "{}"
# create an instance of Tickets from a JSON string
tickets_instance = Tickets.from_json(json)
# print the JSON string representation of the object
print(Tickets.to_json())

# convert the object into a dict
tickets_dict = tickets_instance.to_dict()
# create an instance of Tickets from a dict
tickets_from_dict = Tickets.from_dict(tickets_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


