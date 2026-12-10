# PricingDetails

Pricing details for a particular service or product. This can be of recurring and non-recurring charges. 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **float** | To be used with &#x60;valueType&#x60; and &#x60;type&#x60;. Can be used to denote price or discount for an order or service | [optional] 
**value_type** | [**PricingDetailsValueType**](PricingDetailsValueType.md) |  | [optional] 
**type** | [**PricingDetailsType**](PricingDetailsType.md) |  | [optional] 

## Example

```python
from equinix.services.quotesv2.models.pricing_details import PricingDetails

# TODO update the JSON string below
json = "{}"
# create an instance of PricingDetails from a JSON string
pricing_details_instance = PricingDetails.from_json(json)
# print the JSON string representation of the object
print(PricingDetails.to_json())

# convert the object into a dict
pricing_details_dict = pricing_details_instance.to_dict()
# create an instance of PricingDetails from a dict
pricing_details_from_dict = PricingDetails.from_dict(pricing_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


