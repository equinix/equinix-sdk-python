# AdditionalDetails

These are additional details specific to the asset

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cabinet_number** | **str** |  | [optional] 
**customer_or_carrier_circuit_id** | **str** |  | [optional] 

## Example

```python
from equinix.services.assetsv1.models.additional_details import AdditionalDetails

# TODO update the JSON string below
json = "{}"
# create an instance of AdditionalDetails from a JSON string
additional_details_instance = AdditionalDetails.from_json(json)
# print the JSON string representation of the object
print(AdditionalDetails.to_json())

# convert the object into a dict
additional_details_dict = additional_details_instance.to_dict()
# create an instance of AdditionalDetails from a dict
additional_details_from_dict = AdditionalDetails.from_dict(additional_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


