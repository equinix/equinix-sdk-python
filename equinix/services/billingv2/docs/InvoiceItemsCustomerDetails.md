# InvoiceItemsCustomerDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_name** | **str** | Customer account name | [optional] 
**account_number** | **str** | Customer account number | [optional] 
**region** | [**CustomerDetailsRegion**](CustomerDetailsRegion.md) |  | [optional] 
**legal_entity** | **str** | Name of customer legal entity | [optional] 
**country_code** | [**CountryCode**](CountryCode.md) |  | [optional] 

## Example

```python
from equinix.services.billingv2.models.invoice_items_customer_details import InvoiceItemsCustomerDetails

# TODO update the JSON string below
json = "{}"
# create an instance of InvoiceItemsCustomerDetails from a JSON string
invoice_items_customer_details_instance = InvoiceItemsCustomerDetails.from_json(json)
# print the JSON string representation of the object
print(InvoiceItemsCustomerDetails.to_json())

# convert the object into a dict
invoice_items_customer_details_dict = invoice_items_customer_details_instance.to_dict()
# create an instance of InvoiceItemsCustomerDetails from a dict
invoice_items_customer_details_from_dict = InvoiceItemsCustomerDetails.from_dict(invoice_items_customer_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


