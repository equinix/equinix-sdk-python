# ListAccessPoliciesGrantedOutput

Paginated list of access policy IDs granted to a subject within a project.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**list** | [**List[ListAccessPoliciesGrantedOutputListInner]**](ListAccessPoliciesGrantedOutputListInner.md) |  | 
**next_page_token** | **str** | When paging through results, the NextPageToken indicates what page to read next. It is obtained from the previous   call. | [optional] 

## Example

```python
from equinix.services.stsv1.models.list_access_policies_granted_output import ListAccessPoliciesGrantedOutput

# TODO update the JSON string below
json = "{}"
# create an instance of ListAccessPoliciesGrantedOutput from a JSON string
list_access_policies_granted_output_instance = ListAccessPoliciesGrantedOutput.from_json(json)
# print the JSON string representation of the object
print(ListAccessPoliciesGrantedOutput.to_json())

# convert the object into a dict
list_access_policies_granted_output_dict = list_access_policies_granted_output_instance.to_dict()
# create an instance of ListAccessPoliciesGrantedOutput from a dict
list_access_policies_granted_output_from_dict = ListAccessPoliciesGrantedOutput.from_dict(list_access_policies_granted_output_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


