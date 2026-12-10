# PolicyMaskAllOfSubtract


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**managed_policies** | **List[str]** |  | [optional] 
**managed_permission_sets** | **List[str]** |  | [optional] 

## Example

```python
from equinix.services.accessv1.models.policy_mask_all_of_subtract import PolicyMaskAllOfSubtract

# TODO update the JSON string below
json = "{}"
# create an instance of PolicyMaskAllOfSubtract from a JSON string
policy_mask_all_of_subtract_instance = PolicyMaskAllOfSubtract.from_json(json)
# print the JSON string representation of the object
print(PolicyMaskAllOfSubtract.to_json())

# convert the object into a dict
policy_mask_all_of_subtract_dict = policy_mask_all_of_subtract_instance.to_dict()
# create an instance of PolicyMaskAllOfSubtract from a dict
policy_mask_all_of_subtract_from_dict = PolicyMaskAllOfSubtract.from_dict(policy_mask_all_of_subtract_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


