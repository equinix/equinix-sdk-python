# OrderItem

Order details.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**draw_capacity** | **float** | Maximum, combined power draw of all cabinets in your order, measured in kVA. Applicable values, in 0.5 increments, depend on the IBX data center. | 
**fabric_port** | **bool** | Indicates if a single, primary Fabric port should be included and delivered to one of the ordered cabinets. | 
**number_of_cabinets** | **int** | The number of ordered cabinets. | 
**cabinet_dimensions** | [**Dimensions**](Dimensions.md) |  | 
**pdus** | **bool** | Indicates if an Equinix-recommended set of two PDUs, for single-phase circuit, per cabinet should be installed. | 

## Example

```python
from equinix.services.securecabinetv1.models.order_item import OrderItem

# TODO update the JSON string below
json = "{}"
# create an instance of OrderItem from a JSON string
order_item_instance = OrderItem.from_json(json)
# print the JSON string representation of the object
print(OrderItem.to_json())

# convert the object into a dict
order_item_dict = order_item_instance.to_dict()
# create an instance of OrderItem from a dict
order_item_from_dict = OrderItem.from_dict(order_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


