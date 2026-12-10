# AccessPolicyList

A paginated list of access policies.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**list** | [**List[AccessPolicy]**](AccessPolicy.md) |  | 
**next_page_token** | **str** | When paging through results, the NextPageToken indicates what page to read next. It is obtained from the previous   call. | [optional] 

## Example

```python
from equinix.services.accessv1.models.access_policy_list import AccessPolicyList

# TODO update the JSON string below
json = "{}"
# create an instance of AccessPolicyList from a JSON string
access_policy_list_instance = AccessPolicyList.from_json(json)
# print the JSON string representation of the object
print(AccessPolicyList.to_json())

# convert the object into a dict
access_policy_list_dict = access_policy_list_instance.to_dict()
# create an instance of AccessPolicyList from a dict
access_policy_list_from_dict = AccessPolicyList.from_dict(access_policy_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


