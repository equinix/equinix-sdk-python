# Supports


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Unique identifier for the specific plan. Note that &#x60;id&#x60; can be repeated for rollover plans or plan assignment.  | [optional] 
**account_number** | **str** | Account number of the owner of support plan  | [optional] 
**plan_name** | **str** | Name of support plan | [optional] 
**product_code** | **str** | Equinix product catalog code | [optional] 
**ibxs** | **List[str]** | List of IBXs where support plans can be used | [optional] 
**ibx_specific** | **bool** | When &#x60;true&#x60;, support plans can only be used on a specific IBX.  | [optional] 
**plan_frequency** | [**SupportsPlanFrequency**](SupportsPlanFrequency.md) |  | [optional] 
**purchased_minutes** | **int** | Shows the number of minutes purchased for a specific plan | [optional] 
**assigned_minutes** | **int** | Shows the number of minutes assigned for a specific plan when plan is pro-rated. Plans are pro-rated when they are not purchased on the 1st of the month. | [optional] 
**consumed_minutes** | **int** | Shows the number of minutes consumed for a specific plan | [optional] 
**remaining_minutes** | **int** | Shows the number of minutes remaining for a specific plan | [optional] 
**previous_consumed_minutes** | **int** | Shows the number of minutes consumed in the previous month. This is only  applicable for &#x60;MONTHLY&#x60; and &#x60;MONTHLY_ROLLOVER&#x60; | [optional] 
**current_consumed_minutes** | **int** | Shows the number of minutes consumed in the current month. This is only  applicable for &#x60;MONTHLY&#x60; and &#x60;MONTHLY_ROLLOVER&#x60; | [optional] 
**prepaid_consumed_minutes** | **int** | Shows the number of minutes consumed for prepaid plans. This is only applicable if plan frequency is of &#x60;ANNUAL&#x60;  | [optional] 
**transition_minutes** | **int** | Shows the number of minutes assigned to your end customer. Applicable to resellers only. | [optional] 
**start_date** | **date** | Plan start date in &#x60;YYYY-MM-DD&#x60; format | [optional] 
**end_date** | **date** | Plan end date &#x60;YYYY-MM-DD&#x60; format | [optional] 
**status** | [**SupportsStatus**](SupportsStatus.md) |  | [optional] 
**created_date_time** | **datetime** | Shows the date and time when support plan was created in ISO 8601 format | [optional] 
**updated_date_time** | **datetime** | Shows the date and time when support plan was last updated in ISO 8601 format. | [optional] 
**assignment** | [**Assignment**](Assignment.md) |  | [optional] 

## Example

```python
from equinix.services.supportplansv2.models.supports import Supports

# TODO update the JSON string below
json = "{}"
# create an instance of Supports from a JSON string
supports_instance = Supports.from_json(json)
# print the JSON string representation of the object
print(Supports.to_json())

# convert the object into a dict
supports_dict = supports_instance.to_dict()
# create an instance of Supports from a dict
supports_from_dict = Supports.from_dict(supports_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


