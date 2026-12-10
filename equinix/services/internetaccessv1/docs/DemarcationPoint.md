# DemarcationPoint

Port physical connection (for physical ports only) 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connection_service** | **str** | Connection Service  | 
**media_type** | **str** | Media Type   | 
**connector_type** | **str** | Type of the connector  | 
**cross_connect_id** | **str** |  | [optional] 
**cage_space_id** | **str** |  | 
**cabinet_space_id** | **str** |  | 
**patch_panel** | **str** | Port patch panel | 
**patch_panel_port_a** | **int** | Port patch panel port A | 
**patch_panel_port_b** | **int** | Port patch panel port B | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.demarcation_point import DemarcationPoint

# TODO update the JSON string below
json = "{}"
# create an instance of DemarcationPoint from a JSON string
demarcation_point_instance = DemarcationPoint.from_json(json)
# print the JSON string representation of the object
print(DemarcationPoint.to_json())

# convert the object into a dict
demarcation_point_dict = demarcation_point_instance.to_dict()
# create an instance of DemarcationPoint from a dict
demarcation_point_from_dict = DemarcationPoint.from_dict(demarcation_point_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


