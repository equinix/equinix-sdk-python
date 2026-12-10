# ChangeData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service** | [**ChangeDataService**](ChangeDataService.md) |  | 
**request** | **str** |  | 

## Example

```python
from equinix.services.internetaccessv2.models.change_data import ChangeData

# TODO update the JSON string below
json = "{}"
# create an instance of ChangeData from a JSON string
change_data_instance = ChangeData.from_json(json)
# print the JSON string representation of the object
print(ChangeData.to_json())

# convert the object into a dict
change_data_dict = change_data_instance.to_dict()
# create an instance of ChangeData from a dict
change_data_from_dict = ChangeData.from_dict(change_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


