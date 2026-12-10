# ProductsAvailability

Information about availability of products in one ibx. Missing pdu configuration means that we don't offer pdu there. Missing fabric port speed means that fabric port is not available there. 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ibx** | **str** | IBX data center identifier. | 
**maximum_number_of_cabinets_to_order** | **int** | Maximum number of cabinets that can be ordered in one order in this ibx. | 
**minimum_draw_capacity_per_cabinet** | **float** | The minimum power draw capacity per ordered cabinet. | 
**maximum_draw_capacity_per_cabinet** | **float** | The maximum power draw capacity per ordered cabinet. | 
**cabinet_dimensions** | [**Dimensions**](Dimensions.md) |  | 
**ac_circuit_configuration** | [**AcCircuitConfig**](AcCircuitConfig.md) |  | 
**pdu_configuration** | [**PduConfig**](PduConfig.md) |  | [optional] 
**fabric_port_speed** | [**FabricPortSpeed**](FabricPortSpeed.md) |  | [optional] 

## Example

```python
from equinix.services.securecabinetv1.models.products_availability import ProductsAvailability

# TODO update the JSON string below
json = "{}"
# create an instance of ProductsAvailability from a JSON string
products_availability_instance = ProductsAvailability.from_json(json)
# print the JSON string representation of the object
print(ProductsAvailability.to_json())

# convert the object into a dict
products_availability_dict = products_availability_instance.to_dict()
# create an instance of ProductsAvailability from a dict
products_availability_from_dict = ProductsAvailability.from_dict(products_availability_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


