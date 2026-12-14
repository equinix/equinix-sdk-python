# Port


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tags** | **List[str]** |  | [optional] 
**type** | [**PortType**](PortType.md) |  | 
**uuid** | **UUID** |  | [optional] 
**name** | **str** | Name of the port provided by the client  | [optional] 
**description** | **str** | Description of the port provided by the client  | [optional] 
**bandwidth** | **int** | Entity bandwidth in Mbps  | [optional] 
**encapsulation** | [**PortEncapsulation**](PortEncapsulation.md) |  | [optional] 
**location** | [**PortLocation**](PortLocation.md) |  | [optional] 
**lag** | [**PortLag**](PortLag.md) |  | [optional] 
**connectivity_source** | [**PortConnectivitySource**](PortConnectivitySource.md) |  | [optional] 
**physical_ports** | [**List[PhysicalPort]**](PhysicalPort.md) | Collection of the Physical Ports  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.port import Port

# TODO update the JSON string below
json = "{}"
# create an instance of Port from a JSON string
port_instance = Port.from_json(json)
# print the JSON string representation of the object
print(Port.to_json())

# convert the object into a dict
port_dict = port_instance.to_dict()
# create an instance of Port from a dict
port_from_dict = Port.from_dict(port_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


