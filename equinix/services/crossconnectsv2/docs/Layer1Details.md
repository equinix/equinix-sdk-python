# Layer1Details


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**a_side** | [**ASide**](ASide.md) |  | 
**z_side** | [**ZSide**](ZSide.md) |  | 
**diverse_connections** | [**DiverseConnections**](DiverseConnections.md) |  | [optional] 
**verify_link** | **bool** | When &#x60;true&#x60;, light link verification is carried out. This may incur fixed fee based on your contract pricing. | [optional] 
**circuit_delivery_date** | **date** | Carrier Circuit Delivery Date | [optional] 
**submarine_engineer_required** | **bool** | Set to &#x60;true&#x60; if submarine cable station engineer is required. | [optional] [default to False]

## Example

```python
from equinix.services.crossconnectsv2.models.layer1_details import Layer1Details

# TODO update the JSON string below
json = "{}"
# create an instance of Layer1Details from a JSON string
layer1_details_instance = Layer1Details.from_json(json)
# print the JSON string representation of the object
print(Layer1Details.to_json())

# convert the object into a dict
layer1_details_dict = layer1_details_instance.to_dict()
# create an instance of Layer1Details from a dict
layer1_details_from_dict = Layer1Details.from_dict(layer1_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


