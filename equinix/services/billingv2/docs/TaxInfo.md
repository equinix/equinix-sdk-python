# TaxInfo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **str** | Type of tax imposed for a transaction | [optional] 
**value** | **float** | The corresponding tax value for a given tax type. | [optional] 

## Example

```python
from equinix.services.billingv2.models.tax_info import TaxInfo

# TODO update the JSON string below
json = "{}"
# create an instance of TaxInfo from a JSON string
tax_info_instance = TaxInfo.from_json(json)
# print the JSON string representation of the object
print(TaxInfo.to_json())

# convert the object into a dict
tax_info_dict = tax_info_instance.to_dict()
# create an instance of TaxInfo from a dict
tax_info_from_dict = TaxInfo.from_dict(tax_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


