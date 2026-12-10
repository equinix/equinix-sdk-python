# TermsOfUseDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **int** | Denotes the value of period | [optional] 
**period** | [**TermsOfUseDetailsPeriod**](TermsOfUseDetailsPeriod.md) |  | [optional] 
**type** | [**TermsOfUseDetailsType**](TermsOfUseDetailsType.md) |  | [optional] 

## Example

```python
from equinix.services.quotesv2.models.terms_of_use_details import TermsOfUseDetails

# TODO update the JSON string below
json = "{}"
# create an instance of TermsOfUseDetails from a JSON string
terms_of_use_details_instance = TermsOfUseDetails.from_json(json)
# print the JSON string representation of the object
print(TermsOfUseDetails.to_json())

# convert the object into a dict
terms_of_use_details_dict = terms_of_use_details_instance.to_dict()
# create an instance of TermsOfUseDetails from a dict
terms_of_use_details_from_dict = TermsOfUseDetails.from_dict(terms_of_use_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


