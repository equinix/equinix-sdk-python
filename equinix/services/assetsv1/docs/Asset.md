# Asset

assets details.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**asset_number** | **str** | Asset number. | [optional] 
**serial_number** | **str** | Serial number of the asset. | [optional] 
**order_number** | **str** | Order number associated with the asset/service. | [optional] 
**product_name** | **str** | Product type. | [optional] 
**ibx** | **str** | Ibx of the location. | [optional] 
**cage** | **str** | Cage of the location. | [optional] 
**product_description** | **str** | Product description. | [optional] 
**account_number** | **str** | Account number of the product/services belongs to. | [optional] 
**account_name** | **str** | Account name of the product/services. | [optional] 
**installation_date** | **datetime** | Date time of the product or service is purchased/installed. | [optional] 
**customer_reference_number** | **str** | Customer reference number. | [optional] 
**status** | [**AssetsSummaryStatus**](AssetsSummaryStatus.md) |  | [optional] 
**product_details** | [**List[AssetsProperty]**](AssetsProperty.md) | key/value pairs of product details. | [optional] 

## Example

```python
from equinix.services.assetsv1.models.asset import Asset

# TODO update the JSON string below
json = "{}"
# create an instance of Asset from a JSON string
asset_instance = Asset.from_json(json)
# print the JSON string representation of the object
print(Asset.to_json())

# convert the object into a dict
asset_dict = asset_instance.to_dict()
# create an instance of Asset from a dict
asset_from_dict = Asset.from_dict(asset_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


