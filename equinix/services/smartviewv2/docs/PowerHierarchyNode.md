# PowerHierarchyNode


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**level_type** | [**PowerHierarchyNodeLevelType**](PowerHierarchyNodeLevelType.md) |  | [optional] 
**level_value** | **str** | ibx code, cage us id, cabinet us id, circuit number for levelType ibx, cage, cabinet, circuit resp. | [optional] 
**label** | **str** | ibx code, cage unique space id, cabinet unique space id, circuit label for levelType ibx, cage, cabinet, circuit resp. | [optional] 
**children** | [**List[PowerHierarchyNode]**](PowerHierarchyNode.md) | ibx, cage, cabinet nodes can have cage, cabinet and circuit, circuit nodes as children respectively. Circuit nodes have no children. | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.power_hierarchy_node import PowerHierarchyNode

# TODO update the JSON string below
json = "{}"
# create an instance of PowerHierarchyNode from a JSON string
power_hierarchy_node_instance = PowerHierarchyNode.from_json(json)
# print the JSON string representation of the object
print(PowerHierarchyNode.to_json())

# convert the object into a dict
power_hierarchy_node_dict = power_hierarchy_node_instance.to_dict()
# create an instance of PowerHierarchyNode from a dict
power_hierarchy_node_from_dict = PowerHierarchyNode.from_dict(power_hierarchy_node_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


