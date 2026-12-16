# ServicePurchaseOrderAttachment


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**attachment_id** | **UUID** |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.service_purchase_order_attachment import ServicePurchaseOrderAttachment

# TODO update the JSON string below
json = "{}"
# create an instance of ServicePurchaseOrderAttachment from a JSON string
service_purchase_order_attachment_instance = ServicePurchaseOrderAttachment.from_json(json)
# print the JSON string representation of the object
print(ServicePurchaseOrderAttachment.to_json())

# convert the object into a dict
service_purchase_order_attachment_dict = service_purchase_order_attachment_instance.to_dict()
# create an instance of ServicePurchaseOrderAttachment from a dict
service_purchase_order_attachment_from_dict = ServicePurchaseOrderAttachment.from_dict(service_purchase_order_attachment_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


