# ForeignAccessPolicyRef

A reference to a foreign access policy ERN, with optional conditions.    The :foreign-access-policy value must be an AccessPolicy ERN (not a    permission set ERN).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**foreign_access_policy** | **str** |  | 
**condition** | **str** |  | [optional] 
**ibx_location_condition** | [**IbxLocationCondition**](IbxLocationCondition.md) |  | [optional] 

## Example

```python
from equinix.services.accessv1.models.foreign_access_policy_ref import ForeignAccessPolicyRef

# TODO update the JSON string below
json = "{}"
# create an instance of ForeignAccessPolicyRef from a JSON string
foreign_access_policy_ref_instance = ForeignAccessPolicyRef.from_json(json)
# print the JSON string representation of the object
print(ForeignAccessPolicyRef.to_json())

# convert the object into a dict
foreign_access_policy_ref_dict = foreign_access_policy_ref_instance.to_dict()
# create an instance of ForeignAccessPolicyRef from a dict
foreign_access_policy_ref_from_dict = ForeignAccessPolicyRef.from_dict(foreign_access_policy_ref_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


