# EquipmentInstallRequestServiceDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**device_location** | **str** | Device Location | 
**elevation_drawing_attached** | **bool** | Elevation drawing attached? | 
**installation_point** | **str** | Installation Point | 
**installed_equipment_photo_required** | **bool** | Installed Equipment Photo Required? | 
**mount_hardware_included** | **bool** | Mount hardware included? | 
**patch_devices** | **bool** | Patch Devices? | 
**patching_info** | **str** | Patching info | [optional] 
**power_it_on** | **bool** | Power it on? | 
**need_support_from_a_submarine_cable_station_engineer** | **bool** | This flag is only applicable to Submarine Cable IBXs | [optional] 
**scope_of_work** | **str** | Enter any additional details that will help our technicians execute your request. You may also attach your scope of work as a document if you exceed the character limit in this field. | 

## Example

```python
from equinix.services.smarthandsv1.models.equipment_install_request_service_details import EquipmentInstallRequestServiceDetails

# TODO update the JSON string below
json = "{}"
# create an instance of EquipmentInstallRequestServiceDetails from a JSON string
equipment_install_request_service_details_instance = EquipmentInstallRequestServiceDetails.from_json(json)
# print the JSON string representation of the object
print(EquipmentInstallRequestServiceDetails.to_json())

# convert the object into a dict
equipment_install_request_service_details_dict = equipment_install_request_service_details_instance.to_dict()
# create an instance of EquipmentInstallRequestServiceDetails from a dict
equipment_install_request_service_details_from_dict = EquipmentInstallRequestServiceDetails.from_dict(equipment_install_request_service_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


