# TicketsCancel

Cancelling a ticket

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reason** | **str** | Description of the trouble or issue. | 
**attachments** | [**List[Attachment]**](Attachment.md) | File(s) attached to the ticket. e.g. picture of broken device, scanned copy of bill or charge. To learn about including attachments in your request, see POST Attachments API. | [optional] 

## Example

```python
from equinix.services.ticketsv2.models.tickets_cancel import TicketsCancel

# TODO update the JSON string below
json = "{}"
# create an instance of TicketsCancel from a JSON string
tickets_cancel_instance = TicketsCancel.from_json(json)
# print the JSON string representation of the object
print(TicketsCancel.to_json())

# convert the object into a dict
tickets_cancel_dict = tickets_cancel_instance.to_dict()
# create an instance of TicketsCancel from a dict
tickets_cancel_from_dict = TicketsCancel.from_dict(tickets_cancel_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


