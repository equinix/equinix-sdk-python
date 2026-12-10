# SingleCaseResponseV2OtherDetailsDetailsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**line_id** | **str** | Identifier of the line item. | [optional] 
**parent_line_id** | **str** | Identifier of the parent line item. | [optional] 
**product_type** | [**SingleCaseResponseV2OtherDetailsDetailsInnerProductType**](SingleCaseResponseV2OtherDetailsDetailsInnerProductType.md) |  | [optional] 
**product_offering_code** | **str** | Code of the product offering requested. | [optional] 
**product_code** | **str** | Code of the product requested. | [optional] 
**product_name** | **str** | Name of the product requested. | [optional] 
**status** | [**SingleCaseResponseV2OtherDetailsDetailsInnerStatus**](SingleCaseResponseV2OtherDetailsDetailsInnerStatus.md) |  | [optional] 
**re_open** | **str** | Indicates whether the line item can be reopened. | [optional] 
**respond** | **bool** | Indicates whether a response can be added to the line item. | [optional] 
**ibx** | **str** | IBX data center of the line item. | [optional] 
**cage** | **str** | Cage of the line item. | [optional] 
**request_type** | [**SingleCaseResponseV2OtherDetailsDetailsInnerRequestType**](SingleCaseResponseV2OtherDetailsDetailsInnerRequestType.md) |  | [optional] 
**activity_id** | **str** | Identifier of the activity associated with the line item. | [optional] 
**purchase_order** | **object** | Purchase order associated with the line item. | [optional] 
**estimated_completion** | [**SingleCaseResponseV2OtherDetailsDetailsInnerEstimatedCompletion**](SingleCaseResponseV2OtherDetailsDetailsInnerEstimatedCompletion.md) |  | [optional] 
**updated_date_time** | **datetime** | Date and time the line item was last updated. | [optional] 
**additional_info** | [**List[SingleCaseResponseV2OtherDetailsDetailsInnerAdditionalInfoInner]**](SingleCaseResponseV2OtherDetailsDetailsInnerAdditionalInfoInner.md) | Additional information about the line item as key-value pairs. | [optional] 
**modifiable** | **bool** | Indicates whether the line item can be modified. | [optional] 
**cancellable** | **bool** | Indicates whether the line item can be cancelled. | [optional] 

## Example

```python
from equinix.services.supportv2.models.single_case_response_v2_other_details_details_inner import SingleCaseResponseV2OtherDetailsDetailsInner

# TODO update the JSON string below
json = "{}"
# create an instance of SingleCaseResponseV2OtherDetailsDetailsInner from a JSON string
single_case_response_v2_other_details_details_inner_instance = SingleCaseResponseV2OtherDetailsDetailsInner.from_json(json)
# print the JSON string representation of the object
print(SingleCaseResponseV2OtherDetailsDetailsInner.to_json())

# convert the object into a dict
single_case_response_v2_other_details_details_inner_dict = single_case_response_v2_other_details_details_inner_instance.to_dict()
# create an instance of SingleCaseResponseV2OtherDetailsDetailsInner from a dict
single_case_response_v2_other_details_details_inner_from_dict = SingleCaseResponseV2OtherDetailsDetailsInner.from_dict(single_case_response_v2_other_details_details_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


