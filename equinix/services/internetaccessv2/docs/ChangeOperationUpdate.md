# ChangeOperationUpdate

Change operation data

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**op** | **str** | Operation type. Allowed values: - replace - add - remove  | 
**path** | **str** | Path inside document leading to updated parameter. Allowed values: - /bandwidth - /routingProtocol/ipv4/customerRoutes[*] - /routingProtocol/ipv6/customerRoutes[*]  | 
**value** | **str** | New value for updated parameter.  Allowed value for PA is prefixLength, e.g. \&quot;30\&quot; Allowed value for PI is prefix with subnetSize. e.g. \&quot;192.168.1.0/24\&quot;  | 
**order** | [**ServiceOrder**](ServiceOrder.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv2.models.change_operation_update import ChangeOperationUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of ChangeOperationUpdate from a JSON string
change_operation_update_instance = ChangeOperationUpdate.from_json(json)
# print the JSON string representation of the object
print(ChangeOperationUpdate.to_json())

# convert the object into a dict
change_operation_update_dict = change_operation_update_instance.to_dict()
# create an instance of ChangeOperationUpdate from a dict
change_operation_update_from_dict = ChangeOperationUpdate.from_dict(change_operation_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


