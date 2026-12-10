# TermsAndConditionsPage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pagination** | [**Pagination**](Pagination.md) |  | 
**data** | [**List[TermsAndConditions]**](TermsAndConditions.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.terms_and_conditions_page import TermsAndConditionsPage

# TODO update the JSON string below
json = "{}"
# create an instance of TermsAndConditionsPage from a JSON string
terms_and_conditions_page_instance = TermsAndConditionsPage.from_json(json)
# print the JSON string representation of the object
print(TermsAndConditionsPage.to_json())

# convert the object into a dict
terms_and_conditions_page_dict = terms_and_conditions_page_instance.to_dict()
# create an instance of TermsAndConditionsPage from a dict
terms_and_conditions_page_from_dict = TermsAndConditionsPage.from_dict(terms_and_conditions_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


