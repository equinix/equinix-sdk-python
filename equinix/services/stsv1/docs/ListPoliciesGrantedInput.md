# ListPoliciesGrantedInput

Input for listing the access policies granted to a subject token within a project.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **str** | Globally unique identifier of a project. | 
**subject_token** | **str** | An ID or access token indicating the subject to list granted access policies for | 
**subject_token_type** | [**ListPoliciesGrantedInputSubjectTokenType**](ListPoliciesGrantedInputSubjectTokenType.md) |  | 
**page_size** | **int** | When paging through results, this is an integer indicating the maximum number of results to return. Note, it is   possible for fewer results to be returned even when the end of the result set has not been reached. | [optional] 
**page_token** | **str** | When paging through results, the PageToken is an opaque indicator that identifies a page. | [optional] 

## Example

```python
from equinix.services.stsv1.models.list_policies_granted_input import ListPoliciesGrantedInput

# TODO update the JSON string below
json = "{}"
# create an instance of ListPoliciesGrantedInput from a JSON string
list_policies_granted_input_instance = ListPoliciesGrantedInput.from_json(json)
# print the JSON string representation of the object
print(ListPoliciesGrantedInput.to_json())

# convert the object into a dict
list_policies_granted_input_dict = list_policies_granted_input_instance.to_dict()
# create an instance of ListPoliciesGrantedInput from a dict
list_policies_granted_input_from_dict = ListPoliciesGrantedInput.from_dict(list_policies_granted_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


