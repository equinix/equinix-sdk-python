# VendorConfig

Vendor-specific configuration

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**site_id** | **str** | Physical location within the Viptela overlay network, such as a branch office, or a campus (relevant only for Cisco SD-WANs) | [optional] 
**system_ip_address** | **str** | IP assigned to the router and vSmart controller (relevant only for Cisco SD-WANs) | [optional] 
**license_key** | **str** | License key | [optional] 
**license_secret** | **str** | License secret | [optional] 
**local_id** | **str** | Local ID | [optional] 
**remote_id** | **str** | Remote ID | [optional] 
**management_type** | [**VendorConfigManagementType**](VendorConfigManagementType.md) |  | [optional] 
**controller1** | **str** | For Fortinet devices, this is the System IP address. | [optional] 
**controller2** | **str** | Controller 2 IP address | [optional] 
**serial_number** | **str** | Serial number | [optional] 
**admin_password** | **str** | The administrative password of the device. You can use it to log in to the console. This field is not available for all device types. Should be at least 6 characters long and must include an uppercase letter and a number. This field may be required for some vendors. | [optional] 
**activation_key** | **str** | Activation key | [optional] 
**controller_fqdn** | **str** | Controller FQDN | [optional] 
**root_password** | **str** | Root password | [optional] 
**account_name** | **str** | The name of account. | [optional] 
**hostname** | **str** | The host name. | [optional] 
**account_key** | **str** | The account key. | [optional] 
**appliance_tag** | **str** | The appliance tag. | [optional] 
**user_name** | **str** | This field is rel | [optional] 
**connect_to_cloud_vision** | **bool** | Whether you want your Arista device to connect to Cloud Vision. Only relevant for Arista devices. | [optional] 
**cvp_type** | [**VendorConfigCvpType**](VendorConfigCvpType.md) |  | [optional] 
**cvp_fqdn** | **str** | Fully qualified domain name for Cloud Vision As-a-Service. | [optional] 
**cvp_ip_address** | **str** | Cloud Vision IP address. | [optional] 
**cvaas_port** | **str** | Cloud Vision As-a-Service port. | [optional] 
**cvp_port** | **str** | Cloud Vision port. | [optional] 
**cvp_token** | **str** | Cloud Vision token. | [optional] 
**provisioning_key** | **str** | Only relevant for Zscaler devices | [optional] 
**private_address** | **str** | Private address. Only relevant for BlueCat devices. | [optional] 
**private_cidr_mask** | **str** | Private CIDR mask. Only relevant for BlueCat devices. | [optional] 
**private_gateway** | **str** | Private gateway. Only relevant for BlueCat devices. | [optional] 
**license_id** | **str** | License Id. Only relevant for BlueCat devices. | [optional] 
**panorama_ip_address** | **str** | Provide this field to have Panorama integration. Relevant for Palo Alto Self-Configured devices with Internet Access | [optional] 
**panorama_auth_key** | **str** | Provide this field to have Panorama integration. Relevant for Palo Alto Self-Configured devices with Internet Access | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.vendor_config import VendorConfig

# TODO update the JSON string below
json = "{}"
# create an instance of VendorConfig from a JSON string
vendor_config_instance = VendorConfig.from_json(json)
# print the JSON string representation of the object
print(VendorConfig.to_json())

# convert the object into a dict
vendor_config_dict = vendor_config_instance.to_dict()
# create an instance of VendorConfig from a dict
vendor_config_from_dict = VendorConfig.from_dict(vendor_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


