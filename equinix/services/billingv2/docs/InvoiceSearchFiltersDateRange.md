# InvoiceSearchFiltersDateRange


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start_date_time** | **date** |  | [optional] 
**end_date_time** | **date** |  | [optional] 

## Example

```python
from equinix.services.billingv2.models.invoice_search_filters_date_range import InvoiceSearchFiltersDateRange

# TODO update the JSON string below
json = "{}"
# create an instance of InvoiceSearchFiltersDateRange from a JSON string
invoice_search_filters_date_range_instance = InvoiceSearchFiltersDateRange.from_json(json)
# print the JSON string representation of the object
print(InvoiceSearchFiltersDateRange.to_json())

# convert the object into a dict
invoice_search_filters_date_range_dict = invoice_search_filters_date_range_instance.to_dict()
# create an instance of InvoiceSearchFiltersDateRange from a dict
invoice_search_filters_date_range_from_dict = InvoiceSearchFiltersDateRange.from_dict(invoice_search_filters_date_range_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


