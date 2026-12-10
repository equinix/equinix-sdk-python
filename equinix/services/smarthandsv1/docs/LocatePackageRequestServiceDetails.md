# LocatePackageRequestServiceDetails

Shipment Unpacking

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**shipment_order_number** | **str** | Inbound Shipment Order Number | 
**tracking_number** | **str** | Tracking Number | 
**possible_location** | **str** | Possible Location | 
**package_description** | **str** | Package Description | 
**scope_of_work** | **str** | Enter any additional details that will help our technicians execute your request. You may also attach your scope of work as a document if you exceed the character limit in this field. | 

## Example

```python
from equinix.services.smarthandsv1.models.locate_package_request_service_details import LocatePackageRequestServiceDetails

# TODO update the JSON string below
json = "{}"
# create an instance of LocatePackageRequestServiceDetails from a JSON string
locate_package_request_service_details_instance = LocatePackageRequestServiceDetails.from_json(json)
# print the JSON string representation of the object
print(LocatePackageRequestServiceDetails.to_json())

# convert the object into a dict
locate_package_request_service_details_dict = locate_package_request_service_details_instance.to_dict()
# create an instance of LocatePackageRequestServiceDetails from a dict
locate_package_request_service_details_from_dict = LocatePackageRequestServiceDetails.from_dict(locate_package_request_service_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


