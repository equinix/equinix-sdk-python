# MANAGEDSERVICE0006XXXX


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**call_from_cage** | **bool** | Requirement for the IBX technician to call the technical contact from the cage. If true, IBX technician will call the technical contact from the cage. | [optional] [default to False]
**availability** | [**COMMONREQUESTCODE00000008Availability**](COMMONREQUESTCODE00000008Availability.md) |  | [optional] [default to COMMONREQUESTCODE00000008Availability.ANYTIME]
**timezone** | [**TIMEZONELIST**](TIMEZONELIST.md) |  | [optional] 
**submarine_engineer_required** | **bool** | Requirement for submarine cable station engineering support. | [optional] [default to False]

## Example

```python
from equinix.services.ticketsv2.models.managedservice0006_xxxx import MANAGEDSERVICE0006XXXX

# TODO update the JSON string below
json = "{}"
# create an instance of MANAGEDSERVICE0006XXXX from a JSON string
managedservice0006_xxxx_instance = MANAGEDSERVICE0006XXXX.from_json(json)
# print the JSON string representation of the object
print(MANAGEDSERVICE0006XXXX.to_json())

# convert the object into a dict
managedservice0006_xxxx_dict = managedservice0006_xxxx_instance.to_dict()
# create an instance of MANAGEDSERVICE0006XXXX from a dict
managedservice0006_xxxx_from_dict = MANAGEDSERVICE0006XXXX.from_dict(managedservice0006_xxxx_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


