# HierarchyNode


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**level_type** | [**HierarchyNodeLevelType**](HierarchyNodeLevelType.md) |  | [optional] 
**level_value** | **str** | ibx code, zone us id, cage us id, cabinet us id, sensor number for levelType ibx, zone, cage, cabinet, sensor resp. | [optional] 
**label** | **str** | ibx code, zone unique space id, cage unique space id, cabinet unique space id, sensor number for levelType ibx, zone, cage, cabinet, sensor resp. | [optional] 
**children** | [**List[HierarchyNode]**](HierarchyNode.md) | Nodes one level below this node, in the order ibx, zone, cage, cabinet, sensor. Sensor nodes have no children. | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.hierarchy_node import HierarchyNode

# TODO update the JSON string below
json = "{}"
# create an instance of HierarchyNode from a JSON string
hierarchy_node_instance = HierarchyNode.from_json(json)
# print the JSON string representation of the object
print(HierarchyNode.to_json())

# convert the object into a dict
hierarchy_node_dict = hierarchy_node_instance.to_dict()
# create an instance of HierarchyNode from a dict
hierarchy_node_from_dict = HierarchyNode.from_dict(hierarchy_node_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


