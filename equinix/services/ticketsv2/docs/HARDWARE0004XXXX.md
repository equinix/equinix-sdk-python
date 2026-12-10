# HARDWARE0004XXXX


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**call_from_cage** | **bool** | Requirement for the IBX technician to call the technical contact from the cage. If true, IBX technician will call the technical contact from the cage. | [optional] [default to False]
**availability** | [**COMMONREQUESTCODE00000008Availability**](COMMONREQUESTCODE00000008Availability.md) |  | [optional] [default to COMMONREQUESTCODE00000008Availability.ANYTIME]
**timezone** | [**TIMEZONELIST**](TIMEZONELIST.md) |  | [optional] 
**submarine_engineer_required** | **bool** | Requirement for submarine cable station engineering support. | [optional] [default to False]

## Example

```python
from equinix.services.ticketsv2.models.hardware0004_xxxx import HARDWARE0004XXXX

# TODO update the JSON string below
json = "{}"
# create an instance of HARDWARE0004XXXX from a JSON string
hardware0004_xxxx_instance = HARDWARE0004XXXX.from_json(json)
# print the JSON string representation of the object
print(HARDWARE0004XXXX.to_json())

# convert the object into a dict
hardware0004_xxxx_dict = hardware0004_xxxx_instance.to_dict()
# create an instance of HARDWARE0004XXXX from a dict
hardware0004_xxxx_from_dict = HARDWARE0004XXXX.from_dict(hardware0004_xxxx_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


