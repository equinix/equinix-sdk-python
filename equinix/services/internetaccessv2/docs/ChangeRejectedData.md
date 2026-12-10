# ChangeRejectedData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service** | [**ChangeDataService**](ChangeDataService.md) |  | 
**request** | **str** |  | 
**rejection_reason** | **str** |  | 

## Example

```python
from equinix.services.internetaccessv2.models.change_rejected_data import ChangeRejectedData

# TODO update the JSON string below
json = "{}"
# create an instance of ChangeRejectedData from a JSON string
change_rejected_data_instance = ChangeRejectedData.from_json(json)
# print the JSON string representation of the object
print(ChangeRejectedData.to_json())

# convert the object into a dict
change_rejected_data_dict = change_rejected_data_instance.to_dict()
# create an instance of ChangeRejectedData from a dict
change_rejected_data_from_dict = ChangeRejectedData.from_dict(change_rejected_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


