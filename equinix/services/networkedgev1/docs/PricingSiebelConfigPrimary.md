# PricingSiebelConfigPrimary

An object that has the charges associated with the primary device.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currency** | **str** | The currency of the charges. | [optional] 
**charges** | [**List[Charges]**](Charges.md) |  | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.pricing_siebel_config_primary import PricingSiebelConfigPrimary

# TODO update the JSON string below
json = "{}"
# create an instance of PricingSiebelConfigPrimary from a JSON string
pricing_siebel_config_primary_instance = PricingSiebelConfigPrimary.from_json(json)
# print the JSON string representation of the object
print(PricingSiebelConfigPrimary.to_json())

# convert the object into a dict
pricing_siebel_config_primary_dict = pricing_siebel_config_primary_instance.to_dict()
# create an instance of PricingSiebelConfigPrimary from a dict
pricing_siebel_config_primary_from_dict = PricingSiebelConfigPrimary.from_dict(pricing_siebel_config_primary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


