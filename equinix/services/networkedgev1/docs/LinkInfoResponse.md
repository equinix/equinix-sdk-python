# LinkInfoResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_name** | **str** | Account name | [optional] 
**metro_code** | **str** | Linked metro code | [optional] 
**metro_name** | **str** | Linked metro name | [optional] 
**throughput** | **str** | Metro Throughput. | [optional] 
**throughput_unit** | **str** | Throughput unit. | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.link_info_response import LinkInfoResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkInfoResponse from a JSON string
link_info_response_instance = LinkInfoResponse.from_json(json)
# print the JSON string representation of the object
print(LinkInfoResponse.to_json())

# convert the object into a dict
link_info_response_dict = link_info_response_instance.to_dict()
# create an instance of LinkInfoResponse from a dict
link_info_response_from_dict = LinkInfoResponse.from_dict(link_info_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


