# UserPortDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**port_number** | **float** | Port number that is currently in use | [optional] 
**serial_number** | **str** | Serial number or cable id | [optional] 
**connection_services_name** | [**ConnectionServices**](ConnectionServices.md) |  | [optional] 
**z_side_provider_name** | **str** | Name of Z-Side service provider | [optional] 
**circuit_id** | **str** |  | [optional] 

## Example

```python
from equinix.services.lookupv2.models.user_port_details import UserPortDetails

# TODO update the JSON string below
json = "{}"
# create an instance of UserPortDetails from a JSON string
user_port_details_instance = UserPortDetails.from_json(json)
# print the JSON string representation of the object
print(UserPortDetails.to_json())

# convert the object into a dict
user_port_details_dict = user_port_details_instance.to_dict()
# create an instance of UserPortDetails from a dict
user_port_details_from_dict = UserPortDetails.from_dict(user_port_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


