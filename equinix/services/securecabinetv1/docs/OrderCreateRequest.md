# OrderCreateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_number** | **str** | Identifier of a billing account, with permission to order colocation products. | 
**customer_reference** | **str** | Supplementary identifier for your discretionary use. For example, your internal identifier. | [optional] 
**end_customer_name** | **str** | End customer name. Applicable and required if a reseller billing account is used. | [optional] 
**ibx_code** | **str** | IBX data center identifier. | 
**contract_term** | [**ContractTerm**](ContractTerm.md) |  | 
**order_item** | [**OrderItem**](OrderItem.md) |  | 
**purchase_order_number** | **str** | Purchase order number. Optional, unless the billing account requires it. | [optional] 
**technical_contact** | [**ContactDetails**](ContactDetails.md) |  | [optional] 

## Example

```python
from equinix.services.securecabinetv1.models.order_create_request import OrderCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of OrderCreateRequest from a JSON string
order_create_request_instance = OrderCreateRequest.from_json(json)
# print the JSON string representation of the object
print(OrderCreateRequest.to_json())

# convert the object into a dict
order_create_request_dict = order_create_request_instance.to_dict()
# create an instance of OrderCreateRequest from a dict
order_create_request_from_dict = OrderCreateRequest.from_dict(order_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


