# AccessPoint

Access point object

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**AccessPointType**](AccessPointType.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.access_point import AccessPoint

# TODO update the JSON string below
json = "{}"
# create an instance of AccessPoint from a JSON string
access_point_instance = AccessPoint.from_json(json)
# print the JSON string representation of the object
print(AccessPoint.to_json())

# convert the object into a dict
access_point_dict = access_point_instance.to_dict()
# create an instance of AccessPoint from a dict
access_point_from_dict = AccessPoint.from_dict(access_point_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


