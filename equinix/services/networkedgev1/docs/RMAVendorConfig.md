# RMAVendorConfig

RMA vendor configuration

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**site_id** | **str** | Physical location within the Viptela overlay network, such as a branch office, or a campus (relevant only for Cisco SD-WANs) | [optional] 
**system_ip_address** | **str** | IP assigned to the router and vSmart controller (relevant only for Cisco SD-WANs) | [optional] 
**license_key** | **str** | License key. Mandatory for some devices. | [optional] 
**license_secret** | **str** | License secret (Secret key). Mandatory for some devices. | [optional] 
**controller1** | **str** | For Fortinet devices, this is the System IP address. | [optional] 
**admin_password** | **str** | The administrative password of the device. You can use it to log in to the console. This field is not available for all device types. Should be at least 6 characters long and must include an uppercase letter and a number. This field may be required for some vendors. | [optional] 
**activation_key** | **str** | Available on VMware Orchestration Portal | [optional] 
**provisioning_key** | **str** | Mandatory for Zscaler devices | [optional] 
**panorama_ip_address** | **str** | IP address of the Panorama controller. Provide this value to have Panorama integration. Relevant for Palo Alto Self-Configured devices with Internet Access | [optional] 
**panorama_auth_key** | **str** | This key supports secure onboarding of the Palo Alto firewall devices. Provide this value to have Panorama integration. Relevant for Palo Alto Self-Configured devices with Internet Access. | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.rma_vendor_config import RMAVendorConfig

# TODO update the JSON string below
json = "{}"
# create an instance of RMAVendorConfig from a JSON string
rma_vendor_config_instance = RMAVendorConfig.from_json(json)
# print the JSON string representation of the object
print(RMAVendorConfig.to_json())

# convert the object into a dict
rma_vendor_config_dict = rma_vendor_config_instance.to_dict()
# create an instance of RMAVendorConfig from a dict
rma_vendor_config_from_dict = RMAVendorConfig.from_dict(rma_vendor_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


