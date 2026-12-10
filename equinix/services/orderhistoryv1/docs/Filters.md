# Filters


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ibxs** | **List[str]** | ibxs filter | [optional] 
**product_types** | [**List[ProductTypesEnum]**](ProductTypesEnum.md) | Product(order type) filter | [optional] 
**order_status** | [**List[OrderHeaderStatusEnum]**](OrderHeaderStatusEnum.md) | order status filter | [optional] 
**date_range** | [**FiltersDateRange**](FiltersDateRange.md) |  | [optional] 
**from_date** | **date** | Date Format Should be mm/dd/yyyy.&lt;br/&gt; Not applicable when dateRange is provided. | [optional] 
**to_date** | **date** | Date Format Should be mm/dd/yyyy.&lt;br/&gt; Not applicable when dateRange is provided | [optional] 

## Example

```python
from equinix.services.orderhistoryv1.models.filters import Filters

# TODO update the JSON string below
json = "{}"
# create an instance of Filters from a JSON string
filters_instance = Filters.from_json(json)
# print the JSON string representation of the object
print(Filters.to_json())

# convert the object into a dict
filters_dict = filters_instance.to_dict()
# create an instance of Filters from a dict
filters_from_dict = Filters.from_dict(filters_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


