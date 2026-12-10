# CreateProduct

Product interface

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**CreateProductType**](CreateProductType.md) |  | 
**cross_connect** | [**CreateCrossConnect**](CreateCrossConnect.md) |  | 

## Example

```python
from equinix.services.diloav1.models.create_product import CreateProduct

# TODO update the JSON string below
json = "{}"
# create an instance of CreateProduct from a JSON string
create_product_instance = CreateProduct.from_json(json)
# print the JSON string representation of the object
print(CreateProduct.to_json())

# convert the object into a dict
create_product_dict = create_product_instance.to_dict()
# create an instance of CreateProduct from a dict
create_product_from_dict = CreateProduct.from_dict(create_product_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


