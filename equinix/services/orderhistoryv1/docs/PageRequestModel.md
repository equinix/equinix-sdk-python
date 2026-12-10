# PageRequestModel


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**number** | **int** | Page number indexed from 0. | [optional] 
**size** | **int** | Page Size. | [optional] 

## Example

```python
from equinix.services.orderhistoryv1.models.page_request_model import PageRequestModel

# TODO update the JSON string below
json = "{}"
# create an instance of PageRequestModel from a JSON string
page_request_model_instance = PageRequestModel.from_json(json)
# print the JSON string representation of the object
print(PageRequestModel.to_json())

# convert the object into a dict
page_request_model_dict = page_request_model_instance.to_dict()
# create an instance of PageRequestModel from a dict
page_request_model_from_dict = PageRequestModel.from_dict(page_request_model_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


