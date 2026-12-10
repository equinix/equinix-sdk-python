# CreatePolicyMaskBodySubtract


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**managed_policies** | **List[str]** |  | [optional] 
**managed_permission_sets** | **List[str]** |  | [optional] 

## Example

```python
from equinix.services.accessv1.models.create_policy_mask_body_subtract import CreatePolicyMaskBodySubtract

# TODO update the JSON string below
json = "{}"
# create an instance of CreatePolicyMaskBodySubtract from a JSON string
create_policy_mask_body_subtract_instance = CreatePolicyMaskBodySubtract.from_json(json)
# print the JSON string representation of the object
print(CreatePolicyMaskBodySubtract.to_json())

# convert the object into a dict
create_policy_mask_body_subtract_dict = create_policy_mask_body_subtract_instance.to_dict()
# create an instance of CreatePolicyMaskBodySubtract from a dict
create_policy_mask_body_subtract_from_dict = CreatePolicyMaskBodySubtract.from_dict(create_policy_mask_body_subtract_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


