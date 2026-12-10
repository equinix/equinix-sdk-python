# VirtualDeviceRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_number** | **str** | Account number. Either an account number or accountReferenceId is required. | [optional] 
**account_reference_id** | **str** | AccountReferenceId. This is a temporary ID that can be used to create a device when the account status is still pending, not active. Either an account number or accountReferenceId is required. | [optional] 
**project_id** | **str** | Customer project Id. Check your projectId under Resource Management on Equinix Portal. You should have access to a project to see or create assets under it. Equinix will assign a projectId if you do not provide one. | [optional] 
**version** | **str** | Version. | 
**device_type_code** | [**DeviceTypeCode**](DeviceTypeCode.md) |  | 
**host_name_prefix** | **str** | Host name prefix for identification. Only a-z, A-Z, 0-9, and hyphen(-) are allowed. It should start with a letter and end with a letter or digit. The length should be between 2-30 characters. Exceptions - FTDv 2-14 characters; Aruba 2-24 characters. | [optional] 
**agree_order_terms** | **bool** | To create a device, you must accept the order terms. Call Get Order Terms to review the details. If you are creating an Equinix-Configured device, read your vendor&#39;s terms by calling Get Vendor Terms. | 
**license_mode** | [**VirtualDeviceRequestLicenseMode**](VirtualDeviceRequestLicenseMode.md) |  | 
**license_category** | **str** | This field will be deprecated in the future. | [optional] 
**license_file_id** | **str** | For Juniper devices you need to provide a licenseFileId if you want to BYOL (Bring Your Own License). You get a licenseFileId when you upload a license file by calling license upload API (Upload a license file before creating a virtual device). For Cisco devices, you do not need to provide a licenseFileId at the time of device creation. Once the device is provisioned, you can get the deviceSerialNo by calling Get virtual device {uuid} API. With the deviceSerialNo you can generate a license file on Cisco site. Afterward, you can upload the license file by calling license upload API (Upload a license file after creating a virtual device). | [optional] 
**license_token** | **str** | In case you want to BYOL (Bring Your Own License) for a Palo Alto device, you must provide a license token. This field must have 8 alphanumeric characters. | [optional] 
**day0_text_file_id** | **str** | Some devices require a day0TextFileId. Upload your license file by calling Upload File API. You&#39;ll get a fileUuid in the response. You can enter the value in the day0TextFileId field of the create payload to create a virtual device. Check the payloads of individual devices (provided as Postman Scripts on our API doc site) for details. | [optional] 
**termlength** | **str** | Term length in months. | [optional] 
**metro_code** | **str** | Metro code | 
**package_code** | **str** | Software package code | [optional] 
**ssh_users** | [**List[SshUsers]**](SshUsers.md) | An array of sshUsernames and passwords | [optional] 
**throughput** | **int** | Numeric throughput. For Cisco8KV self-configured devices, you can choose either numeric or tier throughput options. | [optional] 
**throughput_unit** | **str** | Throughput unit. | [optional] 
**tier** | **int** | Tier throughput. Relevant for Cisco8KV devices. For Cisco8KV self-configured devices, you can choose either numeric or tier throughput options. Possible values - 0, 1, 2, 3. Default - 2 | [optional] 
**virtual_device_name** | **str** | Virtual device name for identification. This should be minimum 3 and maximum 50 characters long. | 
**ordering_contact** | **str** | Username of the ordering contact. | [optional] 
**notifications** | **List[str]** | Email addresses for notification. We need a minimum of 1 and no more than 5 email addresses. | 
**acl_details** | [**List[ACLDetails]**](ACLDetails.md) | An array of ACLs | [optional] 
**additional_bandwidth** | **int** | Secondary additional bandwidth to be configured (in Mbps for HA). Default bandwidth provided is 15 Mbps. | [optional] 
**device_management_type** | [**VirtualDeviceRequestDeviceManagementType**](VirtualDeviceRequestDeviceManagementType.md) |  | 
**core** | **int** | The desired number of cores. | 
**interface_count** | **int** | The desired number of interfaces. | [optional] 
**site_id** | **str** | Site ID. | [optional] 
**system_ip_address** | **str** | System IP address. | [optional] 
**vendor_config** | [**VendorConfig**](VendorConfig.md) |  | [optional] 
**user_public_key** | [**UserPublicKeyRequest**](UserPublicKeyRequest.md) |  | [optional] 
**ip_type** | [**VirtualDeviceRequestIpType**](VirtualDeviceRequestIpType.md) |  | [optional] 
**ssh_interface_id** | **str** | You may specify any available interface on the device as the sshInterfaceId. This field is only applicable to self-configured devices. | [optional] 
**smart_license_url** | **str** | License URL. This field is only relevant for Ciso ASAv devices. | [optional] 
**diverse_from_device_uuid** | **str** | Unique ID of an existing device. Use this field to let Equinix know if you want  your new device to be in a different location from any existing virtual device. This field is only meaningful for single devices. | [optional] 
**cluster_details** | [**ClusterConfig**](ClusterConfig.md) |  | [optional] 
**primary_device_uuid** | **str** | This field is mandatory if you are using this API to add a secondary device to an existing primary device. | [optional] 
**connectivity** | [**VirtualDeviceRequestConnectivity**](VirtualDeviceRequestConnectivity.md) |  | [optional] 
**channel_partner** | **str** | The name of the channel partner. | [optional] 
**cloud_init_file_id** | **str** | The Id of a previously uploaded license or cloud_init file. | [optional] 
**purchase_order_number** | **str** | Purchase Order information will be included in your order confirmation email. | [optional] 
**order_reference** | **str** | Enter a short name/number to identify this order on the invoice. | [optional] 
**secondary** | [**VirtualDevicHARequest**](VirtualDevicHARequest.md) |  | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.virtual_device_request import VirtualDeviceRequest

# TODO update the JSON string below
json = "{}"
# create an instance of VirtualDeviceRequest from a JSON string
virtual_device_request_instance = VirtualDeviceRequest.from_json(json)
# print the JSON string representation of the object
print(VirtualDeviceRequest.to_json())

# convert the object into a dict
virtual_device_request_dict = virtual_device_request_instance.to_dict()
# create an instance of VirtualDeviceRequest from a dict
virtual_device_request_from_dict = VirtualDeviceRequest.from_dict(virtual_device_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


