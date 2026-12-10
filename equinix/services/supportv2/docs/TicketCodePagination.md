# TicketCodePagination

Pagination details for the ticket codes returned in `data`.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total** | **int** | Total number of ticket codes matching the request across all pages. | 
**offset** | **int** | Zero-based index of the first item on the current page. | 
**limit** | **int** | Maximum number of items returned per page. | 
**next** | **str** | Relative URL of the next page. Omitted from the response when the current page is the last page. | [optional] 
**previous** | **str** | Relative URL of the previous page. Omitted from the response when the current page is the first page. | [optional] 

## Example

```python
from equinix.services.supportv2.models.ticket_code_pagination import TicketCodePagination

# TODO update the JSON string below
json = "{}"
# create an instance of TicketCodePagination from a JSON string
ticket_code_pagination_instance = TicketCodePagination.from_json(json)
# print the JSON string representation of the object
print(TicketCodePagination.to_json())

# convert the object into a dict
ticket_code_pagination_dict = ticket_code_pagination_instance.to_dict()
# create an instance of TicketCodePagination from a dict
ticket_code_pagination_from_dict = TicketCodePagination.from_dict(ticket_code_pagination_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


