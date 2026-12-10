# ProductAdditionalInfoInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** |  | [optional] 
**value** | **str** |  | [optional] 

## Example

```python
from equinix.services.ordersv2.models.product_additional_info_inner import ProductAdditionalInfoInner

# TODO update the JSON string below
json = "{}"
# create an instance of ProductAdditionalInfoInner from a JSON string
product_additional_info_inner_instance = ProductAdditionalInfoInner.from_json(json)
# print the JSON string representation of the object
print(ProductAdditionalInfoInner.to_json())

# convert the object into a dict
product_additional_info_inner_dict = product_additional_info_inner_instance.to_dict()
# create an instance of ProductAdditionalInfoInner from a dict
product_additional_info_inner_from_dict = ProductAdditionalInfoInner.from_dict(product_additional_info_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


