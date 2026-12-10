# InvoiceSearchFilters


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**InvoiceSearchFiltersDateRange**](InvoiceSearchFiltersDateRange.md) |  | [optional] 
**account_numbers** | **List[str]** |  | [optional] 
**transaction_ids** | **List[str]** |  | [optional] 
**product_codes** | **List[str]** |  | [optional] 

## Example

```python
from equinix.services.billingv2.models.invoice_search_filters import InvoiceSearchFilters

# TODO update the JSON string below
json = "{}"
# create an instance of InvoiceSearchFilters from a JSON string
invoice_search_filters_instance = InvoiceSearchFilters.from_json(json)
# print the JSON string representation of the object
print(InvoiceSearchFilters.to_json())

# convert the object into a dict
invoice_search_filters_dict = invoice_search_filters_instance.to_dict()
# create an instance of InvoiceSearchFilters from a dict
invoice_search_filters_from_dict = InvoiceSearchFilters.from_dict(invoice_search_filters_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


