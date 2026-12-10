# QuoteDetailsAdditionalInfoInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** |  | [optional] 
**value** | **str** |  | [optional] 

## Example

```python
from equinix.services.quotesv2.models.quote_details_additional_info_inner import QuoteDetailsAdditionalInfoInner

# TODO update the JSON string below
json = "{}"
# create an instance of QuoteDetailsAdditionalInfoInner from a JSON string
quote_details_additional_info_inner_instance = QuoteDetailsAdditionalInfoInner.from_json(json)
# print the JSON string representation of the object
print(QuoteDetailsAdditionalInfoInner.to_json())

# convert the object into a dict
quote_details_additional_info_inner_dict = quote_details_additional_info_inner_instance.to_dict()
# create an instance of QuoteDetailsAdditionalInfoInner from a dict
quote_details_additional_info_inner_from_dict = QuoteDetailsAdditionalInfoInner.from_dict(quote_details_additional_info_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


