# VirtualDeviceDetailsResponse

Detailed virtual device information

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_name** | **str** | Account name | [optional] 
**account_number** | **str** | Account number | [optional] 
**created_by** | **str** | Created by user | [optional] 
**created_date_time** | **datetime** | Date and time of creation | [optional] 
**deleted_by** | **str** | Deleted by user | [optional] 
**deleted_date_time** | **datetime** | Date and time of deletion | [optional] 
**device_serial_no** | **str** | Device serial number | [optional] 
**device_type_category** | [**VirtualDeviceDetailsResponseDeviceTypeCategory**](VirtualDeviceDetailsResponseDeviceTypeCategory.md) |  | [optional] 
**diverse_from_device_name** | **str** | The name of a device that is in a location different from this device. | [optional] 
**diverse_from_device_uuid** | **str** | The unique ID of a device that is in a location different from this device. | [optional] 
**device_type_code** | [**DeviceTypeCode**](DeviceTypeCode.md) |  | [optional] 
**device_type_name** | [**DeviceTypeCode**](DeviceTypeCode.md) |  | [optional] 
**expiry** | **str** | Expiry time | [optional] 
**region** | **str** | Region | [optional] 
**device_type_vendor** | [**VirtualDeviceDetailsResponseDeviceTypeVendor**](VirtualDeviceDetailsResponseDeviceTypeVendor.md) |  | [optional] 
**host_name** | **str** | Host name | [optional] 
**uuid** | **str** | Device UUID | [optional] 
**last_updated_by** | **str** | Last updated by user | [optional] 
**last_updated_date_time** | **datetime** | Date and time of last update | [optional] 
**license_file_id** | **str** | License file ID | [optional] 
**license_name** | **str** | License name | [optional] 
**license_status** | [**VirtualDeviceDetailsResponseLicenseStatus**](VirtualDeviceDetailsResponseLicenseStatus.md) |  | [optional] 
**license_type** | [**VirtualDeviceDetailsResponseLicenseType**](VirtualDeviceDetailsResponseLicenseType.md) |  | [optional] 
**metro_code** | **str** | Metro code | [optional] 
**metro_name** | **str** | Metro name | [optional] 
**name** | **str** | Device name | [optional] 
**notifications** | **List[str]** | List of notifications | [optional] 
**package_code** | **str** | Package code | [optional] 
**package_name** | **str** | Package name | [optional] 
**version** | **str** | Device version | [optional] 
**purchase_order_number** | **str** | Purchase order number | [optional] 
**redundancy_type** | [**VirtualDeviceDetailsResponseRedundancyType**](VirtualDeviceDetailsResponseRedundancyType.md) |  | [optional] 
**redundant_uuid** | **str** | Redundant device UUID | [optional] 
**connectivity** | **str** | Connectivity type | [optional] 
**ssh_ip_address** | **str** | SSH IP address | [optional] 
**ssh_ip_fqdn** | **str** | SSH IP FQDN | [optional] 
**ssh_ip_fqdn_status** | [**VirtualDeviceDetailsResponseSshIpFqdnStatus**](VirtualDeviceDetailsResponseSshIpFqdnStatus.md) |  | [optional] 
**status** | [**VirtualDeviceDetailsResponseStatus**](VirtualDeviceDetailsResponseStatus.md) |  | [optional] 
**throughput** | **int** | Throughput | [optional] 
**throughput_unit** | **str** | Throughput unit | [optional] 
**core** | [**CoresDisplayConfig**](CoresDisplayConfig.md) |  | [optional] 
**pricing_details** | [**PricingSiebelConfig**](PricingSiebelConfig.md) |  | [optional] 
**interface_count** | **int** |  | [optional] 
**device_management_type** | [**VirtualDeviceDetailsResponseDeviceManagementType**](VirtualDeviceDetailsResponseDeviceManagementType.md) |  | [optional] 
**plane** | **str** |  | [optional] 
**user_public_key** | [**UserPublicKeyConfig**](UserPublicKeyConfig.md) |  | [optional] 
**management_ip** | **str** |  | [optional] 
**management_gateway_ip** | **str** |  | [optional] 
**public_ip** | **str** |  | [optional] 
**public_gateway_ip** | **str** |  | [optional] 
**primary_dns_name** | **str** | Primary DNS name | [optional] 
**secondary_dns_name** | **str** | Secondary DNS name | [optional] 
**term_length** | **str** | Term length in months. | [optional] 
**new_term_length** | **str** | The term length effective upon the expiration of the current term. | [optional] 
**additional_bandwidth** | **str** | Additional bandwidth | [optional] 
**site_id** | **str** | Site ID | [optional] 
**system_ip_address** | **str** | System IP address | [optional] 
**vendor_config** | [**VendorConfig**](VendorConfig.md) |  | [optional] 
**interfaces** | [**List[InterfaceBasicInfoResponse]**](InterfaceBasicInfoResponse.md) |  | [optional] 
**asn** | **float** | The ASN number. | [optional] 
**channel_partner** | **str** | The name of the channel partner. | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.virtual_device_details_response import VirtualDeviceDetailsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of VirtualDeviceDetailsResponse from a JSON string
virtual_device_details_response_instance = VirtualDeviceDetailsResponse.from_json(json)
# print the JSON string representation of the object
print(VirtualDeviceDetailsResponse.to_json())

# convert the object into a dict
virtual_device_details_response_dict = virtual_device_details_response_instance.to_dict()
# create an instance of VirtualDeviceDetailsResponse from a dict
virtual_device_details_response_from_dict = VirtualDeviceDetailsResponse.from_dict(virtual_device_details_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


