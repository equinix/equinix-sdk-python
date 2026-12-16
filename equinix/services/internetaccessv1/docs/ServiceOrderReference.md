# ServiceOrderReference


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | **str** |  | 
**uuid** | **UUID** |  | 
**type** | [**ServiceOrderType**](ServiceOrderType.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.service_order_reference import ServiceOrderReference

# TODO update the JSON string below
json = "{}"
# create an instance of ServiceOrderReference from a JSON string
service_order_reference_instance = ServiceOrderReference.from_json(json)
# print the JSON string representation of the object
print(ServiceOrderReference.to_json())

# convert the object into a dict
service_order_reference_dict = service_order_reference_instance.to_dict()
# create an instance of ServiceOrderReference from a dict
service_order_reference_from_dict = ServiceOrderReference.from_dict(service_order_reference_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


