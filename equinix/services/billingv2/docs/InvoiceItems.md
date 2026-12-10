# InvoiceItems


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transaction_id** | **str** | Unique identifier for a specific transaction. A transaction type can be an &#x60;INVOICE&#x60; or &#x60;CREDIT_MEMO&#x60;.  | [optional] 
**business_legal_entity** | **str** | Name of the Equinix entity that issued billing document | [optional] 
**region** | [**InvoiceItemsRegion**](InvoiceItemsRegion.md) |  | [optional] 
**country_code** | **str** | Country code of the Equinix legal entity. This is not to be confused with the customer legal entity’s countryCode | [optional] 
**transaction_type** | [**InvoiceItemsTransactionType**](InvoiceItemsTransactionType.md) |  | [optional] 
**transaction_date** | **date** | Date of transaction in &#x60;YYYY-MM-DD&#x60; format | [optional] 
**order_id** | **str** | Unique identifier of the order | [optional] 
**channel** | [**InvoiceItemsChannel**](InvoiceItemsChannel.md) |  | [optional] 
**sub_channel** | [**InvoiceItemsSubChannel**](InvoiceItemsSubChannel.md) |  | [optional] 
**line_number** | **str** | Line number for line item. | [optional] 
**sub_line_number** | **str** | Sub-line number for line item. | [optional] 
**customer_details** | [**InvoiceItemsCustomerDetails**](InvoiceItemsCustomerDetails.md) |  | [optional] 
**purchase_order_number** | **str** | Purchase order number | [optional] 
**billing_agreement_id** | **str** | Billing Agreement Number. | [optional] 
**customer_reference_id** | **str** | Customer Reference Identifier / External Reference Identifier | [optional] 
**prior_adjustment_reference** | **str** | Prior Adjustment Invoice Id or Credit Memo Id | [optional] 
**ibxs** | **List[str]** | Equinix datacenter location code | [optional] 
**recurring_start_date** | **date** | This refers to the start date of &#x60;totalRecurringAmount&#x60; in &#x60;YYYY-MM-DD&#x60; format | [optional] 
**recurring_end_date** | **date** | This refers to the end date of &#x60;totalRecurringAmount&#x60; in &#x60;YYYY-MM-DD&#x60; format | [optional] 
**contacts** | [**List[InvoiceItemsContactsInner]**](InvoiceItemsContactsInner.md) |  | [optional] 
**order_booked_date** | **date** |  | [optional] 
**activity_type** | [**InvoiceItemsActivityType**](InvoiceItemsActivityType.md) |  | [optional] 
**product_category** | **str** | Name of product category. | [optional] 
**product_description** | **str** | Description of the product. | [optional] 
**product_code** | **str** | Product catalog code. | [optional] 
**product_name** | **str** | Product name. | [optional] 
**detailed_description** | **str** |  | [optional] 
**ibx_description** | **str** |  | [optional] 
**quantity** | **float** | The total amount of quantity bought. To be used with &#x60;unitOfMeasure&#x60; | [optional] 
**unit_of_measure** | **str** | Metric of &#x60;quantity&#x60;  | [optional] 
**unit_price** | **float** | The unit price of product / service | [optional] 
**frequency** | [**InvoiceItemsFrequency**](InvoiceItemsFrequency.md) |  | [optional] 
**currency_code** | [**CurrencyCode**](CurrencyCode.md) |  | [optional] 
**local_currency_code** | [**CurrencyCode**](CurrencyCode.md) |  | [optional] 
**exchange_rate** | **float** | The exchange rate used in computing charges when local currency is different from invoice currency.  | [optional] 
**non_recurring_amount** | **float** | Amount of non-recurring charges. | [optional] 
**recurring_amount** | **float** | Amount of recurring charges. | [optional] 
**adjustment** | **float** | Amount of discounts or adjustments applied | [optional] 
**tax_amount** | **float** | Amount of tax applied | [optional] 
**total_amount** | **float** | Net total amount after applicable taxes and discounts.  | [optional] 
**legacy_order_id** | **str** | Order ID that were previously used in legacy orders | [optional] 
**additional_info** | [**List[AdditionalDetailsOfTheProductInner]**](AdditionalDetailsOfTheProductInner.md) |  | [optional] 
**terms_of_use** | [**List[TermsOfUseItems]**](TermsOfUseItems.md) |  | [optional] 

## Example

```python
from equinix.services.billingv2.models.invoice_items import InvoiceItems

# TODO update the JSON string below
json = "{}"
# create an instance of InvoiceItems from a JSON string
invoice_items_instance = InvoiceItems.from_json(json)
# print the JSON string representation of the object
print(InvoiceItems.to_json())

# convert the object into a dict
invoice_items_dict = invoice_items_instance.to_dict()
# create an instance of InvoiceItems from a dict
invoice_items_from_dict = InvoiceItems.from_dict(invoice_items_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


