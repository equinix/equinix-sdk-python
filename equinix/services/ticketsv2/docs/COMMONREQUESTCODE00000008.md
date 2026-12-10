# COMMONREQUESTCODE00000008

Details or requirements to support ticket resolution, depending on the trouble category you are facing.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**call_from_cage** | **bool** | Requirement for the IBX technician to call the technical contact from the cage. If true, IBX technician will call the technical contact from the cage. | [optional] [default to False]
**availability** | [**COMMONREQUESTCODE00000008Availability**](COMMONREQUESTCODE00000008Availability.md) |  | [optional] [default to COMMONREQUESTCODE00000008Availability.ANYTIME]
**timezone** | [**TIMEZONELIST**](TIMEZONELIST.md) |  | [optional] 
**submarine_engineer_required** | **bool** | Requirement for submarine cable station engineering support. | [optional] [default to False]

## Example

```python
from equinix.services.ticketsv2.models.commonrequestcode00000008 import COMMONREQUESTCODE00000008

# TODO update the JSON string below
json = "{}"
# create an instance of COMMONREQUESTCODE00000008 from a JSON string
commonrequestcode00000008_instance = COMMONREQUESTCODE00000008.from_json(json)
# print the JSON string representation of the object
print(COMMONREQUESTCODE00000008.to_json())

# convert the object into a dict
commonrequestcode00000008_dict = commonrequestcode00000008_instance.to_dict()
# create an instance of COMMONREQUESTCODE00000008 from a dict
commonrequestcode00000008_from_dict = COMMONREQUESTCODE00000008.from_dict(commonrequestcode00000008_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


