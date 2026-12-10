# InvoiceSummaryDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transaction_id** | **str** | Unique identifier for a specific transaction. A transaction type can be an &#x60;INVOICE&#x60; or &#x60;CREDIT_MEMO&#x60;.  | [optional] 
**business_legal_entity** | **str** | Name of the Equinix entity that issued billing document | [optional] 
**customer_details** | [**InvoiceSummaryDetailsCustomerDetails**](InvoiceSummaryDetailsCustomerDetails.md) |  | [optional] 
**transaction_type** | [**InvoiceSummaryDetailsTransactionType**](InvoiceSummaryDetailsTransactionType.md) |  | [optional] 
**transaction_date** | **date** | Billing Date | [optional] 
**billing_purchase_order** | **str** | Purchase order reference for invoice. When there are more than 1 applicable purchase order reference, this field will display multiple instead of showing specific purchase order number.  | [optional] 
**billing_cycle** | **str** | The start date which billing is being triggered | [optional] 
**billing_contacts** | [**InvoiceSummaryDetailsBillingContacts**](InvoiceSummaryDetailsBillingContacts.md) |  | [optional] 
**payment_due_date** | **date** | Date which payment is due for the invoice in &#x60;YYYY-MM-DD&#x60; format | [optional] 
**payment_terms** | **str** | Invoice payment terms | [optional] 
**currency_code** | [**CurrencyCode**](CurrencyCode.md) |  | [optional] 
**total_recurring_amount** | **float** | Total recurring charges. | [optional] 
**total_non_recurring_amount** | **float** | Total non-recurring charges. | [optional] 
**total_amount** | **float** | Total invoice charges. This includes recurring and non-recurring charges. | [optional] 
**total_adjustment** | **float** | Total adjustment amount.  | [optional] 
**vat_number** | **str** | Customer VAT Registration number | [optional] 
**payment_instructions** | [**PaymentInstructions**](PaymentInstructions.md) |  | [optional] 
**tax_info** | [**List[TaxInfo]**](TaxInfo.md) |  | [optional] 
**prior_adjustment_info** | [**List[PriorAdjustmentInfo]**](PriorAdjustmentInfo.md) |  | [optional] 
**total_prior_adjustment_amount** | **float** | Adjusted original total amount. | [optional] 

## Example

```python
from equinix.services.billingv2.models.invoice_summary_details import InvoiceSummaryDetails

# TODO update the JSON string below
json = "{}"
# create an instance of InvoiceSummaryDetails from a JSON string
invoice_summary_details_instance = InvoiceSummaryDetails.from_json(json)
# print the JSON string representation of the object
print(InvoiceSummaryDetails.to_json())

# convert the object into a dict
invoice_summary_details_dict = invoice_summary_details_instance.to_dict()
# create an instance of InvoiceSummaryDetails from a dict
invoice_summary_details_from_dict = InvoiceSummaryDetails.from_dict(invoice_summary_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


