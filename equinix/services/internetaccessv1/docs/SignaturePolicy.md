# SignaturePolicy


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**signature** | [**Signature**](Signature.md) |  | 
**click_through_allowed** | **bool** |  | 
**location** | [**SignaturePolicyLocation**](SignaturePolicyLocation.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.signature_policy import SignaturePolicy

# TODO update the JSON string below
json = "{}"
# create an instance of SignaturePolicy from a JSON string
signature_policy_instance = SignaturePolicy.from_json(json)
# print the JSON string representation of the object
print(SignaturePolicy.to_json())

# convert the object into a dict
signature_policy_dict = signature_policy_instance.to_dict()
# create an instance of SignaturePolicy from a dict
signature_policy_from_dict = SignaturePolicy.from_dict(signature_policy_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


