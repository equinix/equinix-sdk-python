# ChangeFailedData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service** | [**ChangeDataService**](ChangeDataService.md) |  | 
**request** | **str** |  | 
**errors** | [**List[Error]**](Error.md) | List of Error Message | 

## Example

```python
from equinix.services.internetaccessv2.models.change_failed_data import ChangeFailedData

# TODO update the JSON string below
json = "{}"
# create an instance of ChangeFailedData from a JSON string
change_failed_data_instance = ChangeFailedData.from_json(json)
# print the JSON string representation of the object
print(ChangeFailedData.to_json())

# convert the object into a dict
change_failed_data_dict = change_failed_data_instance.to_dict()
# create an instance of ChangeFailedData from a dict
change_failed_data_from_dict = ChangeFailedData.from_dict(change_failed_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


