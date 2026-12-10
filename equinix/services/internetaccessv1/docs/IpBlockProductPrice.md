# IpBlockProductPrice

Configuration of the IP block to which the specified connections belong. An IP block is a set of sequential internet protocol (IP) addresses issued to a single entity, such as an internet service provider (ISP). Properties of this object can be used in search in form of JsonPointers, one of ipv4 or ipv6 is required.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **str** | Unique identifier assigned to the IP block. | [optional] 
**type** | [**IpBlockType**](IpBlockType.md) |  | 
**location** | [**AssetLocation**](AssetLocation.md) |  | 
**ipv4** | [**CustomerIpBlock**](CustomerIpBlock.md) |  | [optional] 
**ipv6** | [**CustomerIpBlock**](CustomerIpBlock.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.ip_block_product_price import IpBlockProductPrice

# TODO update the JSON string below
json = "{}"
# create an instance of IpBlockProductPrice from a JSON string
ip_block_product_price_instance = IpBlockProductPrice.from_json(json)
# print the JSON string representation of the object
print(IpBlockProductPrice.to_json())

# convert the object into a dict
ip_block_product_price_dict = ip_block_product_price_instance.to_dict()
# create an instance of IpBlockProductPrice from a dict
ip_block_product_price_from_dict = IpBlockProductPrice.from_dict(ip_block_product_price_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


