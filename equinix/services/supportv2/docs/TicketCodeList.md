# TicketCodeList


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[TicketCode]**](TicketCode.md) | Ticket codes on the current page. | 
**pagination** | [**TicketCodePagination**](TicketCodePagination.md) |  | 

## Example

```python
from equinix.services.supportv2.models.ticket_code_list import TicketCodeList

# TODO update the JSON string below
json = "{}"
# create an instance of TicketCodeList from a JSON string
ticket_code_list_instance = TicketCodeList.from_json(json)
# print the JSON string representation of the object
print(TicketCodeList.to_json())

# convert the object into a dict
ticket_code_list_dict = ticket_code_list_instance.to_dict()
# create an instance of TicketCodeList from a dict
ticket_code_list_from_dict = TicketCodeList.from_dict(ticket_code_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


