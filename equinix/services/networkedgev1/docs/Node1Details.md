# Node1Details

Details of node 1 in a cluster

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**license_file_id** | **str** | License file id is required for Fortinet and Juniper clusters. | [optional] 
**license_token** | **str** | License token is required for Palo Alto clusters. | [optional] 
**vendor_config** | [**VendorConfigDetailsNode1**](VendorConfigDetailsNode1.md) |  | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.node1_details import Node1Details

# TODO update the JSON string below
json = "{}"
# create an instance of Node1Details from a JSON string
node1_details_instance = Node1Details.from_json(json)
# print the JSON string representation of the object
print(Node1Details.to_json())

# convert the object into a dict
node1_details_dict = node1_details_instance.to_dict()
# create an instance of Node1Details from a dict
node1_details_from_dict = Node1Details.from_dict(node1_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


