# PolicyMaskList

A paginated list of project-scoped policy masks.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**list** | [**List[PolicyMask]**](PolicyMask.md) |  | 
**next_page_token** | **str** | When paging through results, the NextPageToken indicates what page to read next. It is obtained from the previous   call. | [optional] 

## Example

```python
from equinix.services.accessv1.models.policy_mask_list import PolicyMaskList

# TODO update the JSON string below
json = "{}"
# create an instance of PolicyMaskList from a JSON string
policy_mask_list_instance = PolicyMaskList.from_json(json)
# print the JSON string representation of the object
print(PolicyMaskList.to_json())

# convert the object into a dict
policy_mask_list_dict = policy_mask_list_instance.to_dict()
# create an instance of PolicyMaskList from a dict
policy_mask_list_from_dict = PolicyMaskList.from_dict(policy_mask_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


