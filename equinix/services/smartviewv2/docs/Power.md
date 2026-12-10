# Power

message data

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**stream_id** | **str** | unique message id | 
**ibx** | **str** | ibx | 
**asset** | [**PowerAssetDetails**](PowerAssetDetails.md) |  | 
**cage** | **str** | cage | [optional] 
**cabinet** | **str** | cabinet | [optional] 
**account_number** | **str** | account number | [optional] 
**description** | **str** | description | [optional] 
**oid** | **str** | oid | [optional] 
**circuit_type** | **str** | circuit type | [optional] 
**real_power** | [**PowerRealPowerValueWithUnit**](PowerRealPowerValueWithUnit.md) |  | [optional] 
**apparent_power** | [**PowerApparentPowerValueWithUnit**](PowerApparentPowerValueWithUnit.md) |  | [optional] 
**contractual_power** | [**PowerContractualPowerValueWithUnit**](PowerContractualPowerValueWithUnit.md) |  | [optional] 
**current** | [**PowerCurrentValueWithUnit**](PowerCurrentValueWithUnit.md) |  | [optional] 
**power_factor** | [**PowerPowerFactorValueWithUnit**](PowerPowerFactorValueWithUnit.md) |  | [optional] 
**sold_current** | [**PowerSoldCurrentValueWithUnit**](PowerSoldCurrentValueWithUnit.md) |  | [optional] 
**sold_power** | [**PowerSoldPowerValueWithUnit**](PowerSoldPowerValueWithUnit.md) |  | [optional] 
**power_consumption_to_contractual** | [**PowerPowerConsumptionToContractualValueWithUnit**](PowerPowerConsumptionToContractualValueWithUnit.md) |  | [optional] 
**cabinet_rating** | [**PowerCabinetRatingValueWithUnit**](PowerCabinetRatingValueWithUnit.md) |  | [optional] 
**peak_last_seven_days** | [**PowerPeakLastSevenDaysValueWithUnit**](PowerPeakLastSevenDaysValueWithUnit.md) |  | [optional] 
**peak_last_seven_days_ratio** | [**PowerPeakLastSevenDaysRatioValueWithUnit**](PowerPeakLastSevenDaysRatioValueWithUnit.md) |  | [optional] 
**peak_last_seven_days_contractual_power** | [**PowerPeakLastSevenDaysContractualPowerValueWithUnit**](PowerPeakLastSevenDaysContractualPowerValueWithUnit.md) |  | [optional] 
**peak_last_seven_days_time** | **str** | peak last seven days time | [optional] 
**last_updated** | **str** | last updated time | [optional] 
**reading_time** | **str** | message reading time | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.power import Power

# TODO update the JSON string below
json = "{}"
# create an instance of Power from a JSON string
power_instance = Power.from_json(json)
# print the JSON string representation of the object
print(Power.to_json())

# convert the object into a dict
power_dict = power_instance.to_dict()
# create an instance of Power from a dict
power_from_dict = Power.from_dict(power_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


