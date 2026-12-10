# InvoiceSummaryResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[InvoiceSummaryDetails]**](InvoiceSummaryDetails.md) |  | [optional] 
**pagination** | [**PaginationSummary**](PaginationSummary.md) |  | [optional] 

## Example

```python
from equinix.services.billingv2.models.invoice_summary_response import InvoiceSummaryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of InvoiceSummaryResponse from a JSON string
invoice_summary_response_instance = InvoiceSummaryResponse.from_json(json)
# print the JSON string representation of the object
print(InvoiceSummaryResponse.to_json())

# convert the object into a dict
invoice_summary_response_dict = invoice_summary_response_instance.to_dict()
# create an instance of InvoiceSummaryResponse from a dict
invoice_summary_response_from_dict = InvoiceSummaryResponse.from_dict(invoice_summary_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


