# AccessPolicyGrantList

A paginated list of access policy grants.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**list** | [**List[AccessPolicyGrant]**](AccessPolicyGrant.md) |  | 
**next_page_token** | **str** | When paging through results, the NextPageToken indicates what page to read next. It is obtained from the previous   call. | [optional] 

## Example

```python
from equinix.services.accessv1.models.access_policy_grant_list import AccessPolicyGrantList

# TODO update the JSON string below
json = "{}"
# create an instance of AccessPolicyGrantList from a JSON string
access_policy_grant_list_instance = AccessPolicyGrantList.from_json(json)
# print the JSON string representation of the object
print(AccessPolicyGrantList.to_json())

# convert the object into a dict
access_policy_grant_list_dict = access_policy_grant_list_instance.to_dict()
# create an instance of AccessPolicyGrantList from a dict
access_policy_grant_list_from_dict = AccessPolicyGrantList.from_dict(access_policy_grant_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


