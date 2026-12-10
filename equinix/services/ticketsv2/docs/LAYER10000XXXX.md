# LAYER10000XXXX


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**call_from_cage** | **bool** | Requirement for the IBX technician to call the technical contact from the cage. If true, IBX technician will call the technical contact from the cage. | [optional] [default to False]
**availability** | [**COMMONREQUESTCODE00000008Availability**](COMMONREQUESTCODE00000008Availability.md) |  | [optional] [default to COMMONREQUESTCODE00000008Availability.ANYTIME]
**timezone** | [**TIMEZONELIST**](TIMEZONELIST.md) |  | [optional] 
**submarine_engineer_required** | **bool** | Requirement for submarine cable station engineering support. | [optional] [default to False]

## Example

```python
from equinix.services.ticketsv2.models.layer10000_xxxx import LAYER10000XXXX

# TODO update the JSON string below
json = "{}"
# create an instance of LAYER10000XXXX from a JSON string
layer10000_xxxx_instance = LAYER10000XXXX.from_json(json)
# print the JSON string representation of the object
print(LAYER10000XXXX.to_json())

# convert the object into a dict
layer10000_xxxx_dict = layer10000_xxxx_instance.to_dict()
# create an instance of LAYER10000XXXX from a dict
layer10000_xxxx_from_dict = LAYER10000XXXX.from_dict(layer10000_xxxx_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


