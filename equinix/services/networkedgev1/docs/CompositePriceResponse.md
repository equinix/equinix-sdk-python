# CompositePriceResponse

Composite pricing response for primary and secondary devices

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**primary** | [**PriceResponse**](PriceResponse.md) |  | [optional] 
**secondary** | [**PriceResponse**](PriceResponse.md) |  | [optional] 
**term_length** | **str** | Term length in months. | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.composite_price_response import CompositePriceResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CompositePriceResponse from a JSON string
composite_price_response_instance = CompositePriceResponse.from_json(json)
# print the JSON string representation of the object
print(CompositePriceResponse.to_json())

# convert the object into a dict
composite_price_response_dict = composite_price_response_instance.to_dict()
# create an instance of CompositePriceResponse from a dict
composite_price_response_from_dict = CompositePriceResponse.from_dict(composite_price_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


