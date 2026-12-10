# PatchCableRemovalRequestServiceDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cross_connects** | [**List[CrossConnectRemoval]**](CrossConnectRemoval.md) |  | 

## Example

```python
from equinix.services.smarthandsv1.models.patch_cable_removal_request_service_details import PatchCableRemovalRequestServiceDetails

# TODO update the JSON string below
json = "{}"
# create an instance of PatchCableRemovalRequestServiceDetails from a JSON string
patch_cable_removal_request_service_details_instance = PatchCableRemovalRequestServiceDetails.from_json(json)
# print the JSON string representation of the object
print(PatchCableRemovalRequestServiceDetails.to_json())

# convert the object into a dict
patch_cable_removal_request_service_details_dict = patch_cable_removal_request_service_details_instance.to_dict()
# create an instance of PatchCableRemovalRequestServiceDetails from a dict
patch_cable_removal_request_service_details_from_dict = PatchCableRemovalRequestServiceDetails.from_dict(patch_cable_removal_request_service_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


