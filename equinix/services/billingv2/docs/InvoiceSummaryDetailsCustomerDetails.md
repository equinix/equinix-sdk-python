# InvoiceSummaryDetailsCustomerDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_name** | **str** | Customer account name | [optional] 
**account_number** | **str** | Customer account number | [optional] 
**region** | [**CustomerDetailsRegion**](CustomerDetailsRegion.md) |  | [optional] 
**account_contact** | **str** | Customer contact name. | [optional] 
**address** | [**AddressDetails**](AddressDetails.md) |  | [optional] 

## Example

```python
from equinix.services.billingv2.models.invoice_summary_details_customer_details import InvoiceSummaryDetailsCustomerDetails

# TODO update the JSON string below
json = "{}"
# create an instance of InvoiceSummaryDetailsCustomerDetails from a JSON string
invoice_summary_details_customer_details_instance = InvoiceSummaryDetailsCustomerDetails.from_json(json)
# print the JSON string representation of the object
print(InvoiceSummaryDetailsCustomerDetails.to_json())

# convert the object into a dict
invoice_summary_details_customer_details_dict = invoice_summary_details_customer_details_instance.to_dict()
# create an instance of InvoiceSummaryDetailsCustomerDetails from a dict
invoice_summary_details_customer_details_from_dict = InvoiceSummaryDetailsCustomerDetails.from_dict(invoice_summary_details_customer_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


