# ASidePrice

A-side (subscriber) connection configuration.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**access_point** | [**ASideAccessPointPrice**](ASideAccessPointPrice.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.a_side_price import ASidePrice

# TODO update the JSON string below
json = "{}"
# create an instance of ASidePrice from a JSON string
a_side_price_instance = ASidePrice.from_json(json)
# print the JSON string representation of the object
print(ASidePrice.to_json())

# convert the object into a dict
a_side_price_dict = a_side_price_instance.to_dict()
# create an instance of ASidePrice from a dict
a_side_price_from_dict = ASidePrice.from_dict(a_side_price_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


