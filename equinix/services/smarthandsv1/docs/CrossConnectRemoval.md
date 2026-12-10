# CrossConnectRemoval


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**serial_number** | **str** | Cross Connect serialNumber | 
**device_cabinet** | **str** | Cross Connect Cabinet | 
**device_connector_type** | **str** | Cross Connect Device Connector Type | 
**device_details** | **str** | Cross Connect Device Details | 
**device_port** | **str** | Cross Connect Device Port | 
**remove_patch_cable_with_live_traffic** | **bool** | Proceed with the de-install if live traffic is detected (Optional). By selecting this option, I agree to the terms of removal with live traffic. Please be advised that Equinix will complete the requested removal based on your instruction and will not be responsible for any service outages resulting from this removal. | [optional] 
**scope_of_work** | **str** | Scope of work | [optional] 

## Example

```python
from equinix.services.smarthandsv1.models.cross_connect_removal import CrossConnectRemoval

# TODO update the JSON string below
json = "{}"
# create an instance of CrossConnectRemoval from a JSON string
cross_connect_removal_instance = CrossConnectRemoval.from_json(json)
# print the JSON string representation of the object
print(CrossConnectRemoval.to_json())

# convert the object into a dict
cross_connect_removal_dict = cross_connect_removal_instance.to_dict()
# create an instance of CrossConnectRemoval from a dict
cross_connect_removal_from_dict = CrossConnectRemoval.from_dict(cross_connect_removal_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


