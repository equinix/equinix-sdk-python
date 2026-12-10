# DeviceRedundancy


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**priority** | [**DeviceRedundancyPriority**](DeviceRedundancyPriority.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.device_redundancy import DeviceRedundancy

# TODO update the JSON string below
json = "{}"
# create an instance of DeviceRedundancy from a JSON string
device_redundancy_instance = DeviceRedundancy.from_json(json)
# print the JSON string representation of the object
print(DeviceRedundancy.to_json())

# convert the object into a dict
device_redundancy_dict = device_redundancy_instance.to_dict()
# create an instance of DeviceRedundancy from a dict
device_redundancy_from_dict = DeviceRedundancy.from_dict(device_redundancy_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


