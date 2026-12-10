# CageEscortRequestServiceDetails

Escort to Open Cage/Open Cabinet

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**duration_visit** | [**CageEscortRequestServiceDetailsDurationVisit**](CageEscortRequestServiceDetailsDurationVisit.md) |  | 
**open_cabinet_for_visitor** | **bool** | Open the Cabinet for the Visitor? | 
**scope_of_work** | **str** | Enter any additional details that will help our technicians execute your request. You may also attach your scope of work as a document if you exceed the character limit in this field. | 
**supervision_req_for_visitor** | **bool** | Supervision Required For the Visitor? | 
**work_visit_order_number** | **str** | Work Visit Order Number | 

## Example

```python
from equinix.services.smarthandsv1.models.cage_escort_request_service_details import CageEscortRequestServiceDetails

# TODO update the JSON string below
json = "{}"
# create an instance of CageEscortRequestServiceDetails from a JSON string
cage_escort_request_service_details_instance = CageEscortRequestServiceDetails.from_json(json)
# print the JSON string representation of the object
print(CageEscortRequestServiceDetails.to_json())

# convert the object into a dict
cage_escort_request_service_details_dict = cage_escort_request_service_details_instance.to_dict()
# create an instance of CageEscortRequestServiceDetails from a dict
cage_escort_request_service_details_from_dict = CageEscortRequestServiceDetails.from_dict(cage_escort_request_service_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


