# InvoiceItemsContactsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**first_name** | **str** | First name of contact | [optional] 
**last_name** | **str** | Last name of contact | [optional] 
**type** | [**InvoiceItemsContactsInnerType**](InvoiceItemsContactsInnerType.md) |  | [optional] 

## Example

```python
from equinix.services.billingv2.models.invoice_items_contacts_inner import InvoiceItemsContactsInner

# TODO update the JSON string below
json = "{}"
# create an instance of InvoiceItemsContactsInner from a JSON string
invoice_items_contacts_inner_instance = InvoiceItemsContactsInner.from_json(json)
# print the JSON string representation of the object
print(InvoiceItemsContactsInner.to_json())

# convert the object into a dict
invoice_items_contacts_inner_dict = invoice_items_contacts_inner_instance.to_dict()
# create an instance of InvoiceItemsContactsInner from a dict
invoice_items_contacts_inner_from_dict = InvoiceItemsContactsInner.from_dict(invoice_items_contacts_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


