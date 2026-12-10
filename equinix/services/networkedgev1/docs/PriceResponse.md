# PriceResponse

Pricing details response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**billing_commencement_date_time** | **datetime** | Billing commencement date. | [optional] 
**billing_enabled** | **bool** | Whether billing is enabled. | [optional] 
**charges** | [**List[Charges]**](Charges.md) | An array of the monthly recurring charges. | [optional] 
**currency** | **str** | Currency. | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.price_response import PriceResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PriceResponse from a JSON string
price_response_instance = PriceResponse.from_json(json)
# print the JSON string representation of the object
print(PriceResponse.to_json())

# convert the object into a dict
price_response_dict = price_response_instance.to_dict()
# create an instance of PriceResponse from a dict
price_response_from_dict = PriceResponse.from_dict(price_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


