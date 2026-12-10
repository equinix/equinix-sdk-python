# PowerDataPayLoad


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ibx** | **str** | ibx code | [optional] 
**account_no** | **str** | customer account number | [optional] 
**level_type** | [**PowerDataPayLoadLevelType**](PowerDataPayLoadLevelType.md) |  | [optional] 
**level_value** | **str** | power hierarchy node levelValue linked to the power data | [optional] 
**is_alarm** | **str** | returns boolean based on breakertip alarm | [optional] 
**kva** | **float** | power consumption in kva | [optional] 
**amps** | **float** | instantaneous current amp reading on circuits | [optional] 
**sold_kva** | **float** | maximum amp draw allowable on a circuit | [optional] 
**cabinet_rating** | **float** | Deprecated, returns null. | [optional] 
**contractual_kva** | **float** | The maximum power draw contractually allowable in a private cage. | [optional] 
**usable_kva** | **float** | maximum allowable draw of all installed primary circuits in the cabinet. Returned at cabinet and circuit levels. null otherwise. | [optional] 
**percentage_kva** | **float** | Calculated as kva / contractualKva at IBX and cage levels, and kva / usableKva at cabinet and circuit levels. | [optional] 
**comparison_data** | **object** | Deprecated, returns null. | [optional] 
**peak_kva_last_seven_days** | **float** | Deprecated, returns null. | [optional] 
**peak_kva_last_seven_days_percentage** | **float** | Deprecated, returns null. | [optional] 
**peak_kva_last_seven_days_contractual_kva** | **float** | Deprecated, returns null. | [optional] 
**peak_kva_last_seven_days_time** | **int** | Deprecated, returns null. | [optional] 
**sold_amps** | **int** | circuit description when the levelType is circuit. Null otherwise. | [optional] 
**primary_kva** | **float** | the sum of instantaneous power draw reading on all the primary circuits within the levelType. | [optional] 
**redundant_kva** | **float** | the sum of instantaneous power draw reading on all the redundant circuits within the levelType. | [optional] 
**kw** | **str** | measure of real power expressed in kilowatt applicable for ibxs that have capability of energy meter reading|value will be \&quot;NA\&quot; for AMER and APAC regions | [optional] 
**power_factor** | **str** | The ratio between real power and apparent power in a circuit. Returned at circuit level only. null otherwise. | [optional] 
**reading_time** | **str** | date-time when the latest value was read in (epoc - milliseconds). | [optional] 
**last_updated_time** | **str** | date-time when the latest value was updated (epoc - milliseconds). | [optional] 
**customer_name** | **str** |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.power_data_pay_load import PowerDataPayLoad

# TODO update the JSON string below
json = "{}"
# create an instance of PowerDataPayLoad from a JSON string
power_data_pay_load_instance = PowerDataPayLoad.from_json(json)
# print the JSON string representation of the object
print(PowerDataPayLoad.to_json())

# convert the object into a dict
power_data_pay_load_dict = power_data_pay_load_instance.to_dict()
# create an instance of PowerDataPayLoad from a dict
power_data_pay_load_from_dict = PowerDataPayLoad.from_dict(power_data_pay_load_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


