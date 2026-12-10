# Node0Details

Details of node 0 in a cluster

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**license_file_id** | **str** | License file id is required for Fortinet and Juniper clusters. | [optional] 
**license_token** | **str** | License token is required for Palo Alto clusters. | [optional] 
**vendor_config** | [**VendorConfigDetailsNode0**](VendorConfigDetailsNode0.md) |  | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.node0_details import Node0Details

# TODO update the JSON string below
json = "{}"
# create an instance of Node0Details from a JSON string
node0_details_instance = Node0Details.from_json(json)
# print the JSON string representation of the object
print(Node0Details.to_json())

# convert the object into a dict
node0_details_dict = node0_details_instance.to_dict()
# create an instance of Node0Details from a dict
node0_details_from_dict = Node0Details.from_dict(node0_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


