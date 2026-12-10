# TermsAndConditions


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**text** | **str** |  | 
**version** | **str** |  | 
**location** | [**TermsAndConditionsLocation**](TermsAndConditionsLocation.md) |  | 
**account** | [**TermsAndConditionsAccount**](TermsAndConditionsAccount.md) |  | 
**connectivity_source** | [**TermsAndConditionsConnectivitySource**](TermsAndConditionsConnectivitySource.md) |  | 
**type** | [**TermsAndConditionsType**](TermsAndConditionsType.md) |  | [default to TermsAndConditionsType.TERMS_AND_CONDITIONS]
**product** | [**GetTermsAndConditionsProductParameter**](GetTermsAndConditionsProductParameter.md) |  | 
**language** | **str** |  | 

## Example

```python
from equinix.services.internetaccessv1.models.terms_and_conditions import TermsAndConditions

# TODO update the JSON string below
json = "{}"
# create an instance of TermsAndConditions from a JSON string
terms_and_conditions_instance = TermsAndConditions.from_json(json)
# print the JSON string representation of the object
print(TermsAndConditions.to_json())

# convert the object into a dict
terms_and_conditions_dict = terms_and_conditions_instance.to_dict()
# create an instance of TermsAndConditions from a dict
terms_and_conditions_from_dict = TermsAndConditions.from_dict(terms_and_conditions_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


