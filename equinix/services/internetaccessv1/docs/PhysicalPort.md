# PhysicalPort


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**PhysicalPortType**](PhysicalPortType.md) |  | 
**speed** | **int** | Entity bandwidth in Mbps  | 
**demarcation_point** | [**DemarcationPoint**](DemarcationPoint.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.physical_port import PhysicalPort

# TODO update the JSON string below
json = "{}"
# create an instance of PhysicalPort from a JSON string
physical_port_instance = PhysicalPort.from_json(json)
# print the JSON string representation of the object
print(PhysicalPort.to_json())

# convert the object into a dict
physical_port_dict = physical_port_instance.to_dict()
# create an instance of PhysicalPort from a dict
physical_port_from_dict = PhysicalPort.from_dict(physical_port_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


