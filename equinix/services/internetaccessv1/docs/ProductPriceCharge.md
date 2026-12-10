# ProductPriceCharge

Price Charge

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**PriceChargeType**](PriceChargeType.md) |  | 
**price** | **float** | Offering price | 
**unit** | [**PriceChargeUnit**](PriceChargeUnit.md) |  | 
**product** | [**ProductInfo**](ProductInfo.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.product_price_charge import ProductPriceCharge

# TODO update the JSON string below
json = "{}"
# create an instance of ProductPriceCharge from a JSON string
product_price_charge_instance = ProductPriceCharge.from_json(json)
# print the JSON string representation of the object
print(ProductPriceCharge.to_json())

# convert the object into a dict
product_price_charge_dict = product_price_charge_instance.to_dict()
# create an instance of ProductPriceCharge from a dict
product_price_charge_from_dict = ProductPriceCharge.from_dict(product_price_charge_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


