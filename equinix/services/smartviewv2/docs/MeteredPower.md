# MeteredPower

message data

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**stream_id** | **str** | unique message id | 
**ibx** | **str** | ibx | 
**asset** | [**MeteredPowerAssetDetails**](MeteredPowerAssetDetails.md) |  | 
**cage** | **str** | cage | [optional] 
**cage_serial_no** | **str** | cage serial number | [optional] 
**account_number** | **str** | account number | [optional] 
**tag** | [**MeteredPowerTagDetails**](MeteredPowerTagDetails.md) |  | 
**reading** | [**MeteredPowerValueWithUnit**](MeteredPowerValueWithUnit.md) |  | 
**reading_time** | **str** | message reading time | [optional] 
**data_quality** | **str** | data quality - Good | Bad | Uncertain | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.metered_power import MeteredPower

# TODO update the JSON string below
json = "{}"
# create an instance of MeteredPower from a JSON string
metered_power_instance = MeteredPower.from_json(json)
# print the JSON string representation of the object
print(MeteredPower.to_json())

# convert the object into a dict
metered_power_dict = metered_power_instance.to_dict()
# create an instance of MeteredPower from a dict
metered_power_from_dict = MeteredPower.from_dict(metered_power_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


