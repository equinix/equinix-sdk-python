# InvoiceResponseSearch


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[InvoiceItems]**](InvoiceItems.md) |  | [optional] 
**pagination** | [**PaginationSearch**](PaginationSearch.md) |  | [optional] 

## Example

```python
from equinix.services.billingv2.models.invoice_response_search import InvoiceResponseSearch

# TODO update the JSON string below
json = "{}"
# create an instance of InvoiceResponseSearch from a JSON string
invoice_response_search_instance = InvoiceResponseSearch.from_json(json)
# print the JSON string representation of the object
print(InvoiceResponseSearch.to_json())

# convert the object into a dict
invoice_response_search_dict = invoice_response_search_instance.to_dict()
# create an instance of InvoiceResponseSearch from a dict
invoice_response_search_from_dict = InvoiceResponseSearch.from_dict(invoice_response_search_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


