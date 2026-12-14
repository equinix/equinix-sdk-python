# ForeignAccessPolicyRef

A reference to a foreign access policy ERN, with optional conditions.    The :foreign-access-policy value must be an AccessPolicy ERN (not a    permission set ERN).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**foreign_access_policy** | **str** | Equinix resource name, a universally unique identifier for a resource across all clouds, regions, and   services. Formatted as   \&quot;ern:&amp;lt;cloudId&amp;gt;:&amp;lt;serviceId&amp;gt;:&amp;lt;regionId&amp;gt;:&amp;lt;projectId&amp;gt;:&amp;lt;resourceType&amp;gt;:&amp;lt;resourceId&amp;gt;\&quot;. | 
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


