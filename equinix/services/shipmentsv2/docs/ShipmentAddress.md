# ShipmentAddress


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**carrier_account_number** | **str** | Shipment Carrier account number | [optional] 
**ship_to_name** | **str** | Shipment receiver name | [optional] 
**address_line1** | **str** | Address line 1 | [optional] 
**address_line2** | **str** | Address line 2 | [optional] 
**city** | **str** | City name. | [optional] 
**state** | **str** | State of the city. | [optional] 
**country_code** | [**ShipmentAddressCountryCode**](ShipmentAddressCountryCode.md) |  | [optional] 
**zip_code** | **str** | Postal address | [optional] 
**phone_number** | **str** | Ship To contact phone number | [optional] 

## Example

```python
from equinix.services.shipmentsv2.models.shipment_address import ShipmentAddress

# TODO update the JSON string below
json = "{}"
# create an instance of ShipmentAddress from a JSON string
shipment_address_instance = ShipmentAddress.from_json(json)
# print the JSON string representation of the object
print(ShipmentAddress.to_json())

# convert the object into a dict
shipment_address_dict = shipment_address_instance.to_dict()
# create an instance of ShipmentAddress from a dict
shipment_address_from_dict = ShipmentAddress.from_dict(shipment_address_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


