# ASideAccessPointPrice

A carrier-neutral network hub linking internet access providers.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**AccessPointType**](AccessPointType.md) |  | 
**location** | [**AssetLocation**](AssetLocation.md) |  | 
**port** | [**AccessPointPortPrice**](AccessPointPortPrice.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.a_side_access_point_price import ASideAccessPointPrice

# TODO update the JSON string below
json = "{}"
# create an instance of ASideAccessPointPrice from a JSON string
a_side_access_point_price_instance = ASideAccessPointPrice.from_json(json)
# print the JSON string representation of the object
print(ASideAccessPointPrice.to_json())

# convert the object into a dict
a_side_access_point_price_dict = a_side_access_point_price_instance.to_dict()
# create an instance of ASideAccessPointPrice from a dict
a_side_access_point_price_from_dict = ASideAccessPointPrice.from_dict(a_side_access_point_price_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


