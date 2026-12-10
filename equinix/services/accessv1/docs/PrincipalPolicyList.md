# PrincipalPolicyList

A paginated list of principal policies.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**list** | [**List[PrincipalPolicy]**](PrincipalPolicy.md) |  | 
**next_page_token** | **str** | When paging through results, the NextPageToken indicates what page to read next. It is obtained from the previous   call. | [optional] 

## Example

```python
from equinix.services.accessv1.models.principal_policy_list import PrincipalPolicyList

# TODO update the JSON string below
json = "{}"
# create an instance of PrincipalPolicyList from a JSON string
principal_policy_list_instance = PrincipalPolicyList.from_json(json)
# print the JSON string representation of the object
print(PrincipalPolicyList.to_json())

# convert the object into a dict
principal_policy_list_dict = principal_policy_list_instance.to_dict()
# create an instance of PrincipalPolicyList from a dict
principal_policy_list_from_dict = PrincipalPolicyList.from_dict(principal_policy_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


