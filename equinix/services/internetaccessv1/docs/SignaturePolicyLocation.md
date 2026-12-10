# SignaturePolicyLocation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**country_code** | **str** |  | 

## Example

```python
from equinix.services.internetaccessv1.models.signature_policy_location import SignaturePolicyLocation

# TODO update the JSON string below
json = "{}"
# create an instance of SignaturePolicyLocation from a JSON string
signature_policy_location_instance = SignaturePolicyLocation.from_json(json)
# print the JSON string representation of the object
print(SignaturePolicyLocation.to_json())

# convert the object into a dict
signature_policy_location_dict = signature_policy_location_instance.to_dict()
# create an instance of SignaturePolicyLocation from a dict
signature_policy_location_from_dict = SignaturePolicyLocation.from_dict(signature_policy_location_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


