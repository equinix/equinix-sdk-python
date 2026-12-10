# CrossConnectInstall


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**serial_number** | **str** | Cross Connect serialNumber | 
**device_cabinet** | **str** | Cross Connect Cabinet | 
**device_connector_type** | **str** | Cross Connect Device Connector Type | 
**device_details** | **str** | Cross Connect Device Details | 
**device_port** | **str** | Cross Connect Device Port | 
**light_link_verification** | **bool** | Cross Connect Light Link Verification (Optional). Select this option if you would like a light reading provided and tx/rx verification after the cross connect is completed. In order to verify the correct transmit/receive alignment, please ensure your Z-Side Cross Connect Partner has their end fully extended to their equipment and their port is enabled. A separate billable activity will be created. | [optional] 
**scope_of_work** | **str** | Scope of work | [optional] 

## Example

```python
from equinix.services.smarthandsv1.models.cross_connect_install import CrossConnectInstall

# TODO update the JSON string below
json = "{}"
# create an instance of CrossConnectInstall from a JSON string
cross_connect_install_instance = CrossConnectInstall.from_json(json)
# print the JSON string representation of the object
print(CrossConnectInstall.to_json())

# convert the object into a dict
cross_connect_install_dict = cross_connect_install_instance.to_dict()
# create an instance of CrossConnectInstall from a dict
cross_connect_install_from_dict = CrossConnectInstall.from_dict(cross_connect_install_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


