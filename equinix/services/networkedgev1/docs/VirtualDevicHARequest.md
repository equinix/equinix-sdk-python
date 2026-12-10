# VirtualDevicHARequest

Request to create a secondary HA device

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_number** | **str** | Account number | [optional] 
**account_reference_id** | **str** | Account reference ID | [optional] 
**version** | **str** | You can only choose a version for the secondary device when adding a secondary device to an existing device. | [optional] 
**additional_bandwidth** | **int** | Secondary additional bandwidth to be configured (in Mbps for HA). Default bandwidth provided is 15 Mbps. | [optional] 
**license_file_id** | **str** | License file ID | [optional] 
**license_token** | **str** | License token | [optional] 
**day0_text_file_id** | **str** | Some devices require a day0TextFileId. Upload your license file by calling Upload File API. You&#39;ll get a fileUuid in the response. You can enter the value in the day0TextFileId field of the create payload to create a virtual device. Check the payloads of individual devices (provided as Postman Scripts on our API doc site) for details. | [optional] 
**metro_code** | **str** | Metro code | 
**notifications** | **List[str]** | List of email addresses for notifications | 
**acl_details** | [**List[ACLDetails]**](ACLDetails.md) | An array of ACLs | [optional] 
**ssh_users** | [**List[SshUserOperationRequest]**](SshUserOperationRequest.md) | List of SSH users | [optional] 
**virtual_device_name** | **str** | Virtual Device Name | 
**host_name_prefix** | **str** | Host name prefix for identification. Only a-z, A-Z, 0-9, and hyphen(-) are allowed. It should start with a letter and end with a letter or digit. The length should be between 2-30 characters. Exceptions - FTDv 2-14 characters; Aruba 2-24 characters. | [optional] 
**site_id** | **str** | Site ID | [optional] 
**system_ip_address** | **str** | System IP address | [optional] 
**vendor_config** | [**VendorConfig**](VendorConfig.md) |  | [optional] 
**ssh_interface_id** | **str** | You may specify any available interface on the device as the sshInterfaceId. This field is only applicable to self-configured devices. | [optional] 
**smart_license_url** | **str** | License URL. This field is only relevant for Ciso ASAv devices. | [optional] 
**cloud_init_file_id** | **str** | The Id of a previously uploaded license or cloud_init file. | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.virtual_devic_ha_request import VirtualDevicHARequest

# TODO update the JSON string below
json = "{}"
# create an instance of VirtualDevicHARequest from a JSON string
virtual_devic_ha_request_instance = VirtualDevicHARequest.from_json(json)
# print the JSON string representation of the object
print(VirtualDevicHARequest.to_json())

# convert the object into a dict
virtual_devic_ha_request_dict = virtual_devic_ha_request_instance.to_dict()
# create an instance of VirtualDevicHARequest from a dict
virtual_devic_ha_request_from_dict = VirtualDevicHARequest.from_dict(virtual_devic_ha_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


