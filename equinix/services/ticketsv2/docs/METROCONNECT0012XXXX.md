# METROCONNECT0012XXXX


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**call_from_cage** | **bool** | Requirement for the IBX technician to call the technical contact from the cage. If true, IBX technician will call the technical contact from the cage. | [optional] [default to False]
**availability** | [**COMMONREQUESTCODE00000008Availability**](COMMONREQUESTCODE00000008Availability.md) |  | [optional] [default to COMMONREQUESTCODE00000008Availability.ANYTIME]
**timezone** | [**TIMEZONELIST**](TIMEZONELIST.md) |  | [optional] 
**submarine_engineer_required** | **bool** | Requirement for submarine cable station engineering support. | [optional] [default to False]

## Example

```python
from equinix.services.ticketsv2.models.metroconnect0012_xxxx import METROCONNECT0012XXXX

# TODO update the JSON string below
json = "{}"
# create an instance of METROCONNECT0012XXXX from a JSON string
metroconnect0012_xxxx_instance = METROCONNECT0012XXXX.from_json(json)
# print the JSON string representation of the object
print(METROCONNECT0012XXXX.to_json())

# convert the object into a dict
metroconnect0012_xxxx_dict = metroconnect0012_xxxx_instance.to_dict()
# create an instance of METROCONNECT0012XXXX from a dict
metroconnect0012_xxxx_from_dict = METROCONNECT0012XXXX.from_dict(metroconnect0012_xxxx_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


