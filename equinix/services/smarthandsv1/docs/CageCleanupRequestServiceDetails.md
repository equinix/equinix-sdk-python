# CageCleanupRequestServiceDetails

Cage Cleanup

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**permission_to_discard_boxes** | **bool** | Permission To Discard Boxes? | 
**damp_moist_mop_required** | **bool** | Is Damp Moist Mop Requested? | 
**scope_of_work** | **str** | Enter any additional details that will help our technicians execute your request. You may also attach your scope of work as a document if you exceed the character limit in this field. | 

## Example

```python
from equinix.services.smarthandsv1.models.cage_cleanup_request_service_details import CageCleanupRequestServiceDetails

# TODO update the JSON string below
json = "{}"
# create an instance of CageCleanupRequestServiceDetails from a JSON string
cage_cleanup_request_service_details_instance = CageCleanupRequestServiceDetails.from_json(json)
# print the JSON string representation of the object
print(CageCleanupRequestServiceDetails.to_json())

# convert the object into a dict
cage_cleanup_request_service_details_dict = cage_cleanup_request_service_details_instance.to_dict()
# create an instance of CageCleanupRequestServiceDetails from a dict
cage_cleanup_request_service_details_from_dict = CageCleanupRequestServiceDetails.from_dict(cage_cleanup_request_service_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


