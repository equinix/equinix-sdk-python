# Charges

Details of charges

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **str** | The description of the charge, whether it is for the virtual device, the device license, or the additional bandwidth. | [optional] 
**monthly_recurring_charges** | **str** | The monthly charges. | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.charges import Charges

# TODO update the JSON string below
json = "{}"
# create an instance of Charges from a JSON string
charges_instance = Charges.from_json(json)
# print the JSON string representation of the object
print(Charges.to_json())

# convert the object into a dict
charges_dict = charges_instance.to_dict()
# create an instance of Charges from a dict
charges_from_dict = Charges.from_dict(charges_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


