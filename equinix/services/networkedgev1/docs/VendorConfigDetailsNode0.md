# VendorConfigDetailsNode0

Vendor configuration for node 0

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hostname** | **str** | The host name. Only a-z, A-Z, 0-9, and hyphen(-) are allowed. It should start with a letter and end with a letter or digit. The length should be between 2-30 characters. Exceptions - FTDv 2-14; Aruba 2-24. | [optional] 
**activation_key** | **str** | Activation key for the device. | [optional] 
**controller_fqdn** | **str** | Controller FQDN. | [optional] 
**root_password** | **str** | Root password for the device. | [optional] 
**admin_password** | **str** | The administrative password of the device. You can use it to log in to the console. This field is not available for all device types. | [optional] 
**controller1** | **str** | Controller 1 IP address. | [optional] 
**panorama_ip_address** | **str** | IP address of the Panorama controller. Provide this value to have Panorama integration. Relevant for Palo Alto Self-Configured devices with Internet Access | [optional] 
**panorama_auth_key** | **str** | This key supports secure onboarding of the Palo Alto firewall devices. Provide this value to have Panorama integration. Relevant for Palo Alto Self-Configured devices with Internet Access. | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.vendor_config_details_node0 import VendorConfigDetailsNode0

# TODO update the JSON string below
json = "{}"
# create an instance of VendorConfigDetailsNode0 from a JSON string
vendor_config_details_node0_instance = VendorConfigDetailsNode0.from_json(json)
# print the JSON string representation of the object
print(VendorConfigDetailsNode0.to_json())

# convert the object into a dict
vendor_config_details_node0_dict = vendor_config_details_node0_instance.to_dict()
# create an instance of VendorConfigDetailsNode0 from a dict
vendor_config_details_node0_from_dict = VendorConfigDetailsNode0.from_dict(vendor_config_details_node0_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


