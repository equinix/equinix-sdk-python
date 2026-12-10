# TicketsModify

Modifying a ticket

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**contacts** | [**List[ContactRequestRegisteredUserUpdate]**](ContactRequestRegisteredUserUpdate.md) | List of persons who will be contacted for this ticket. | 

## Example

```python
from equinix.services.ticketsv2.models.tickets_modify import TicketsModify

# TODO update the JSON string below
json = "{}"
# create an instance of TicketsModify from a JSON string
tickets_modify_instance = TicketsModify.from_json(json)
# print the JSON string representation of the object
print(TicketsModify.to_json())

# convert the object into a dict
tickets_modify_dict = tickets_modify_instance.to_dict()
# create an instance of TicketsModify from a dict
tickets_modify_from_dict = TicketsModify.from_dict(tickets_modify_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


