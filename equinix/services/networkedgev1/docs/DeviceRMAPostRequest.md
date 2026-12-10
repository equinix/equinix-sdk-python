# DeviceRMAPostRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**version** | **str** | Any version you want. | 
**cloud_init_file_id** | **str** | For a C8KV device, this is the Id of the uploaded bootstrap file. Upload your Cisco bootstrap file by calling Upload File. In the response, you&#39;ll get a fileUuid that you can enter here as cloudInitFileId. This field may be required for some vendors. | [optional] 
**license_file_id** | **str** | This is the Id of the uploaded license file. For a CSR1KV SDWAN device, upload your license file by calling Upload License File. In the response, you&#39;ll get a fileId that you can enter here as licenseFileId. This field may be required for some vendors. | [optional] 
**token** | **str** | License token. For a cluster, you will need to provide license tokens for both node0 and node1. To get the exact payload for different vendors, check the Postman script on the API Reference page of online documentation. | [optional] 
**vendor_config** | [**RMAVendorConfig**](RMAVendorConfig.md) |  | [optional] 
**user_public_key** | [**UserPublicKeyRequest**](UserPublicKeyRequest.md) |  | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.device_rma_post_request import DeviceRMAPostRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DeviceRMAPostRequest from a JSON string
device_rma_post_request_instance = DeviceRMAPostRequest.from_json(json)
# print the JSON string representation of the object
print(DeviceRMAPostRequest.to_json())

# convert the object into a dict
device_rma_post_request_dict = device_rma_post_request_instance.to_dict()
# create an instance of DeviceRMAPostRequest from a dict
device_rma_post_request_from_dict = DeviceRMAPostRequest.from_dict(device_rma_post_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


