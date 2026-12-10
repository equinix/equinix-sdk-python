# SingleCaseResponseV2OtherDetails

Additional details of the case, such as category, status history and product line items.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**contact_ucmid** | **str** | Identifier of the case contact. | [optional] 
**record_type** | [**SingleCaseResponseV2OtherDetailsRecordType**](SingleCaseResponseV2OtherDetailsRecordType.md) |  | [optional] 
**sub_channel** | [**SingleCaseResponseV2OtherDetailsSubChannel**](SingleCaseResponseV2OtherDetailsSubChannel.md) |  | [optional] 
**final_scheduled_date** | **datetime** | A datetime string with format YYYY-MM-DDTHH:mm:ss.sssZ. | [optional] 
**category** | **str** | Category of the case. | [optional] 
**sub_category** | **str** | Sub-category of the case. | [optional] 
**description** | **str** | Description of the case. | [optional] 
**updated_date_time** | **datetime** | A datetime string with format YYYY-MM-DDTHH:mm:ss.sssZ. | [optional] 
**updated_by_full_name** | **str** | Identifier of the user who last updated the case. | [optional] 
**requested_termination_date** | **date** | Date on which termination of the service is requested. | [optional] 
**status_history** | [**List[SingleCaseResponseV2OtherDetailsStatusHistoryInner]**](SingleCaseResponseV2OtherDetailsStatusHistoryInner.md) | History of the status changes of the case. | [optional] 
**purchase_orders** | **List[str]** | Purchase order numbers associated with the case. | [optional] 
**products** | **List[str]** | Products associated with the case. | [optional] 
**product_offering_codes** | **List[str]** | Product offering codes associated with the case. | [optional] 
**details** | [**List[SingleCaseResponseV2OtherDetailsDetailsInner]**](SingleCaseResponseV2OtherDetailsDetailsInner.md) | Line items of the case, one per product requested. | [optional] 
**additional_info** | [**List[SingleCaseResponseV2OtherDetailsAdditionalInfoInner]**](SingleCaseResponseV2OtherDetailsAdditionalInfoInner.md) | Additional information about the case as key-value pairs. | [optional] 
**modifiable** | **bool** | Indicates whether the case can be modified. | [optional] 
**re_open** | **bool** | Indicates whether the case can be reopened. | [optional] 
**cancellable** | **bool** | Indicates whether the case can be cancelled. | [optional] 
**respond** | **bool** | Indicates whether a response can be added to the case. | [optional] 

## Example

```python
from equinix.services.supportv2.models.single_case_response_v2_other_details import SingleCaseResponseV2OtherDetails

# TODO update the JSON string below
json = "{}"
# create an instance of SingleCaseResponseV2OtherDetails from a JSON string
single_case_response_v2_other_details_instance = SingleCaseResponseV2OtherDetails.from_json(json)
# print the JSON string representation of the object
print(SingleCaseResponseV2OtherDetails.to_json())

# convert the object into a dict
single_case_response_v2_other_details_dict = single_case_response_v2_other_details_instance.to_dict()
# create an instance of SingleCaseResponseV2OtherDetails from a dict
single_case_response_v2_other_details_from_dict = SingleCaseResponseV2OtherDetails.from_dict(single_case_response_v2_other_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


