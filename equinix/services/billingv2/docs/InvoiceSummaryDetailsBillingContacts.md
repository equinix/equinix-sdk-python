# InvoiceSummaryDetailsBillingContacts


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**first_name** | **str** | First name of the contact. | [optional] 
**last_name** | **str** | Last name of the contact. | [optional] 
**details** | [**List[ContactDetails]**](ContactDetails.md) | Reference of the related party, could be a party reference or a party role reference | [optional] 

## Example

```python
from equinix.services.billingv2.models.invoice_summary_details_billing_contacts import InvoiceSummaryDetailsBillingContacts

# TODO update the JSON string below
json = "{}"
# create an instance of InvoiceSummaryDetailsBillingContacts from a JSON string
invoice_summary_details_billing_contacts_instance = InvoiceSummaryDetailsBillingContacts.from_json(json)
# print the JSON string representation of the object
print(InvoiceSummaryDetailsBillingContacts.to_json())

# convert the object into a dict
invoice_summary_details_billing_contacts_dict = invoice_summary_details_billing_contacts_instance.to_dict()
# create an instance of InvoiceSummaryDetailsBillingContacts from a dict
invoice_summary_details_billing_contacts_from_dict = InvoiceSummaryDetailsBillingContacts.from_dict(invoice_summary_details_billing_contacts_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


