# ListAccessPoliciesGrantedOutputListInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**access_policy_id** | **str** | Uniquely identifies an access policy within a project. | 

## Example

```python
from equinix.services.stsv1.models.list_access_policies_granted_output_list_inner import ListAccessPoliciesGrantedOutputListInner

# TODO update the JSON string below
json = "{}"
# create an instance of ListAccessPoliciesGrantedOutputListInner from a JSON string
list_access_policies_granted_output_list_inner_instance = ListAccessPoliciesGrantedOutputListInner.from_json(json)
# print the JSON string representation of the object
print(ListAccessPoliciesGrantedOutputListInner.to_json())

# convert the object into a dict
list_access_policies_granted_output_list_inner_dict = list_access_policies_granted_output_list_inner_instance.to_dict()
# create an instance of ListAccessPoliciesGrantedOutputListInner from a dict
list_access_policies_granted_output_list_inner_from_dict = ListAccessPoliciesGrantedOutputListInner.from_dict(list_access_policies_granted_output_list_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


