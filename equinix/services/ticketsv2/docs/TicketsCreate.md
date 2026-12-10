# TicketsCreate

A ticket is a record of an issue in a ticket management system.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | [**TicketsCreateCode**](TicketsCreateCode.md) |  | 
**description** | **str** | Description of the trouble or issue. | 
**primary_id** | **str** | Primary reference identifier. | 
**occurred_date_time** | **datetime** | Date and time the issue occurred. | 
**secondary_id** | **str** | Secondary reference identifier | [optional] 
**customer_reference_id** | **str** | Customer Reference Number / External Reference Number. | [optional] 
**attachments** | [**List[Attachment]**](Attachment.md) | File(s) attached to the ticket. e.g. picture of broken device, scanned copy of bill or charge. To learn about including attachments in your request, see POST Attachments API. | [optional] 
**contacts** | [**List[TicketsCreateContactsInner]**](TicketsCreateContactsInner.md) | List of persons who will be contacted for this ticket. | [optional] 
**details** | [**TicketsDetails**](TicketsDetails.md) |  | [optional] 

## Example

```python
from equinix.services.ticketsv2.models.tickets_create import TicketsCreate

# TODO update the JSON string below
json = "{}"
# create an instance of TicketsCreate from a JSON string
tickets_create_instance = TicketsCreate.from_json(json)
# print the JSON string representation of the object
print(TicketsCreate.to_json())

# convert the object into a dict
tickets_create_dict = tickets_create_instance.to_dict()
# create an instance of TicketsCreate from a dict
tickets_create_from_dict = TicketsCreate.from_dict(tickets_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


