# ClusterNodeDetails

Details of the nodes in a cluster

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**node0** | [**Node0Details**](Node0Details.md) |  | [optional] 
**node1** | [**Node1Details**](Node1Details.md) |  | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.cluster_node_details import ClusterNodeDetails

# TODO update the JSON string below
json = "{}"
# create an instance of ClusterNodeDetails from a JSON string
cluster_node_details_instance = ClusterNodeDetails.from_json(json)
# print the JSON string representation of the object
print(ClusterNodeDetails.to_json())

# convert the object into a dict
cluster_node_details_dict = cluster_node_details_instance.to_dict()
# create an instance of ClusterNodeDetails from a dict
cluster_node_details_from_dict = ClusterNodeDetails.from_dict(cluster_node_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


