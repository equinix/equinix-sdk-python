# SingleCaseResponseV2OtherDetailsStatusHistoryInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**StatusResponse**](StatusResponse.md) |  | [optional] 
**created_date** | **datetime** | A datetime string with format YYYY-MM-DDTHH:mm:ss.sssZ. | [optional] 

## Example

```python
from equinix.services.supportv2.models.single_case_response_v2_other_details_status_history_inner import SingleCaseResponseV2OtherDetailsStatusHistoryInner

# TODO update the JSON string below
json = "{}"
# create an instance of SingleCaseResponseV2OtherDetailsStatusHistoryInner from a JSON string
single_case_response_v2_other_details_status_history_inner_instance = SingleCaseResponseV2OtherDetailsStatusHistoryInner.from_json(json)
# print the JSON string representation of the object
print(SingleCaseResponseV2OtherDetailsStatusHistoryInner.to_json())

# convert the object into a dict
single_case_response_v2_other_details_status_history_inner_dict = single_case_response_v2_other_details_status_history_inner_instance.to_dict()
# create an instance of SingleCaseResponseV2OtherDetailsStatusHistoryInner from a dict
single_case_response_v2_other_details_status_history_inner_from_dict = SingleCaseResponseV2OtherDetailsStatusHistoryInner.from_dict(single_case_response_v2_other_details_status_history_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


