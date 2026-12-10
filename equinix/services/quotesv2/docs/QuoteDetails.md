# QuoteDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**line_id** | **str** | Unique identifier associated with line item. | [optional] 
**parent_line_id** | **str** | Unique identifier associated with &#x60;lineId&#x60; to denote hierarchy of the product. When this field is null, item is at root level. | [optional] 
**root_line_id** | **str** | Unique identifier to specify root item. Useful when product order hierarchy exceeds 2. | [optional] 
**ibx** | **str** | Location code of Equinix datacenter | [optional] 
**cage** | **str** | Cage ID | [optional] 
**product_description** | **str** | Description of the product.  | [optional] 
**product_type** | [**QuoteDetailsProductType**](QuoteDetailsProductType.md) |  | [optional] 
**product_code** | **str** | Equinix Product catalog code. | [optional] 
**product_name** | **str** | Product name | [optional] 
**assetizable** | **bool** | When this value is &#x60;true&#x60;, line item is assetizable. | [optional] 
**line_item_modified** | **bool** | When this value is &#x60;true&#x60;, it means there are changes to POE. | [optional] 
**quantity** | **float** | The total amount of quantity bought. To be used with &#x60;unitOfMeasure&#x60; to derive value | [optional] 
**unit_of_measure** | [**QuoteDetailsUnitOfMeasure**](QuoteDetailsUnitOfMeasure.md) |  | [optional] 
**unit_pricing** | [**List[PricingDetails]**](PricingDetails.md) |  | [optional] 
**total_pricing** | [**List[PricingDetails]**](PricingDetails.md) |  | [optional] 
**request_type** | [**QuoteDetailsRequestType**](QuoteDetailsRequestType.md) |  | [optional] 
**additional_info** | [**List[QuoteDetailsAdditionalInfoInner]**](QuoteDetailsAdditionalInfoInner.md) | This section is reserved to display product specific information | [optional] 

## Example

```python
from equinix.services.quotesv2.models.quote_details import QuoteDetails

# TODO update the JSON string below
json = "{}"
# create an instance of QuoteDetails from a JSON string
quote_details_instance = QuoteDetails.from_json(json)
# print the JSON string representation of the object
print(QuoteDetails.to_json())

# convert the object into a dict
quote_details_dict = quote_details_instance.to_dict()
# create an instance of QuoteDetails from a dict
quote_details_from_dict = QuoteDetails.from_dict(quote_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


