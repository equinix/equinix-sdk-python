# InterfaceBasicInfoResponse

Basic interface information

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **float** | Interface ID. | [optional] 
**name** | **str** | Interface name. | [optional] 
**status** | [**InterfaceBasicInfoResponseStatus**](InterfaceBasicInfoResponseStatus.md) |  | [optional] 
**operation_status** | [**InterfaceBasicInfoResponseOperationStatus**](InterfaceBasicInfoResponseOperationStatus.md) |  | [optional] 
**mac_address** | **str** | MAC address. | [optional] 
**ip_address** | **str** | IP address. | [optional] 
**assigned_type** | [**InterfaceBasicInfoResponseAssignedType**](InterfaceBasicInfoResponseAssignedType.md) |  | [optional] 
**type** | [**InterfaceBasicInfoResponseType**](InterfaceBasicInfoResponseType.md) |  | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.interface_basic_info_response import InterfaceBasicInfoResponse

# TODO update the JSON string below
json = "{}"
# create an instance of InterfaceBasicInfoResponse from a JSON string
interface_basic_info_response_instance = InterfaceBasicInfoResponse.from_json(json)
# print the JSON string representation of the object
print(InterfaceBasicInfoResponse.to_json())

# convert the object into a dict
interface_basic_info_response_dict = interface_basic_info_response_instance.to_dict()
# create an instance of InterfaceBasicInfoResponse from a dict
interface_basic_info_response_from_dict = InterfaceBasicInfoResponse.from_dict(interface_basic_info_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


