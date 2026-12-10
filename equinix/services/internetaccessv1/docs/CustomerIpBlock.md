# CustomerIpBlock


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prefix_length** | **int** | The IPv6 routing prefix, sometimes called a subnet mask, is the network portion of an IP address. The prefix length is an integer between 1 and 128 (inclusive) that represents the number of bits set to 1, such as /24 or /60. | 

## Example

```python
from equinix.services.internetaccessv1.models.customer_ip_block import CustomerIpBlock

# TODO update the JSON string below
json = "{}"
# create an instance of CustomerIpBlock from a JSON string
customer_ip_block_instance = CustomerIpBlock.from_json(json)
# print the JSON string representation of the object
print(CustomerIpBlock.to_json())

# convert the object into a dict
customer_ip_block_dict = customer_ip_block_instance.to_dict()
# create an instance of CustomerIpBlock from a dict
customer_ip_block_from_dict = CustomerIpBlock.from_dict(customer_ip_block_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


