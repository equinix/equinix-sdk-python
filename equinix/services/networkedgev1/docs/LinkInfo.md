# LinkInfo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_number** | **str** | Account number. Either an account number or an accountreferenceId is required to create a link group. | [optional] 
**throughput** | **str** | Metro Throughput. | [optional] 
**throughput_unit** | **str** | Throughput unit. | [optional] 
**metro_code** | **str** | Metro you want to link. | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.link_info import LinkInfo

# TODO update the JSON string below
json = "{}"
# create an instance of LinkInfo from a JSON string
link_info_instance = LinkInfo.from_json(json)
# print the JSON string representation of the object
print(LinkInfo.to_json())

# convert the object into a dict
link_info_dict = link_info_instance.to_dict()
# create an instance of LinkInfo from a dict
link_info_from_dict = LinkInfo.from_dict(link_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


