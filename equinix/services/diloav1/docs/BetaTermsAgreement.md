# BetaTermsAgreement

Beta Terms Agreement

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**agreement_accepted** | **bool** | User-accepted beta terms. | [optional] 

## Example

```python
from equinix.services.diloav1.models.beta_terms_agreement import BetaTermsAgreement

# TODO update the JSON string below
json = "{}"
# create an instance of BetaTermsAgreement from a JSON string
beta_terms_agreement_instance = BetaTermsAgreement.from_json(json)
# print the JSON string representation of the object
print(BetaTermsAgreement.to_json())

# convert the object into a dict
beta_terms_agreement_dict = beta_terms_agreement_instance.to_dict()
# create an instance of BetaTermsAgreement from a dict
beta_terms_agreement_from_dict = BetaTermsAgreement.from_dict(beta_terms_agreement_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


