# TermsOfUseItems


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **int** | Denotes the value of period | [optional] 
**type** | [**TermsOfUseItemsType**](TermsOfUseItemsType.md) |  | [optional] 
**period** | [**TermsOfUseItemsPeriod**](TermsOfUseItemsPeriod.md) |  | [optional] 

## Example

```python
from equinix.services.billingv2.models.terms_of_use_items import TermsOfUseItems

# TODO update the JSON string below
json = "{}"
# create an instance of TermsOfUseItems from a JSON string
terms_of_use_items_instance = TermsOfUseItems.from_json(json)
# print the JSON string representation of the object
print(TermsOfUseItems.to_json())

# convert the object into a dict
terms_of_use_items_dict = terms_of_use_items_instance.to_dict()
# create an instance of TermsOfUseItems from a dict
terms_of_use_items_from_dict = TermsOfUseItems.from_dict(terms_of_use_items_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


