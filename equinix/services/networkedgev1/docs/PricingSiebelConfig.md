# PricingSiebelConfig

An object that has the pricing and other details of a Siebel order.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**term_length** | **str** | The termlength of the Siebel order. | [optional] 
**order_number** | **str** | The order number. | [optional] 
**core** | **int** | The core selection on Siebel. | [optional] 
**throughput** | **str** | Throughput. | [optional] 
**throughput_unit** | **str** | The throughput unit. | [optional] 
**package_code** | **str** | The software package code. | [optional] 
**additional_bandwidth** | **str** | The additional bandwidth selection on Siebel. | [optional] 
**primary** | [**PricingSiebelConfigPrimary**](PricingSiebelConfigPrimary.md) |  | [optional] 
**secondary** | [**PricingSiebelConfigSecondary**](PricingSiebelConfigSecondary.md) |  | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.pricing_siebel_config import PricingSiebelConfig

# TODO update the JSON string below
json = "{}"
# create an instance of PricingSiebelConfig from a JSON string
pricing_siebel_config_instance = PricingSiebelConfig.from_json(json)
# print the JSON string representation of the object
print(PricingSiebelConfig.to_json())

# convert the object into a dict
pricing_siebel_config_dict = pricing_siebel_config_instance.to_dict()
# create an instance of PricingSiebelConfig from a dict
pricing_siebel_config_from_dict = PricingSiebelConfig.from_dict(pricing_siebel_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


