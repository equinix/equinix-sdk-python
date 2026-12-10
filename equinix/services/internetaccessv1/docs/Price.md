# Price


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | **str** | An absolute URL that returns specified pricing data | 
**type** | [**ProductType**](ProductType.md) |  | 
**code** | **str** | Equinix-assigned product code | 
**name** | **str** | Full product name | 
**description** | **str** | Product description | [optional] 
**account** | [**CustomerAccount**](CustomerAccount.md) |  | [optional] 
**currency** | [**CurrencyCode**](CurrencyCode.md) |  | 
**category** | [**PriceCategory**](PriceCategory.md) |  | 
**charges** | [**List[ProductPriceCharge]**](ProductPriceCharge.md) |  | 
**summary** | [**PriceSummary**](PriceSummary.md) |  | 
**service** | [**ServicePrice**](ServicePrice.md) |  | [optional] 
**ip_block** | [**IpBlockProductPrice**](IpBlockProductPrice.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.price import Price

# TODO update the JSON string below
json = "{}"
# create an instance of Price from a JSON string
price_instance = Price.from_json(json)
# print the JSON string representation of the object
print(Price.to_json())

# convert the object into a dict
price_dict = price_instance.to_dict()
# create an instance of Price from a dict
price_from_dict = Price.from_dict(price_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


