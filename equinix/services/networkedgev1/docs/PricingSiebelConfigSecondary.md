# PricingSiebelConfigSecondary

An object that has the charges associated with the secondary device.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currency** | **str** | The currency of the charges. | [optional] 
**charges** | [**List[Charges]**](Charges.md) |  | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.pricing_siebel_config_secondary import PricingSiebelConfigSecondary

# TODO update the JSON string below
json = "{}"
# create an instance of PricingSiebelConfigSecondary from a JSON string
pricing_siebel_config_secondary_instance = PricingSiebelConfigSecondary.from_json(json)
# print the JSON string representation of the object
print(PricingSiebelConfigSecondary.to_json())

# convert the object into a dict
pricing_siebel_config_secondary_dict = pricing_siebel_config_secondary_instance.to_dict()
# create an instance of PricingSiebelConfigSecondary from a dict
pricing_siebel_config_secondary_from_dict = PricingSiebelConfigSecondary.from_dict(pricing_siebel_config_secondary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


