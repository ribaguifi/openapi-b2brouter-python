# OrderClient

Represents a client as an object

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Client ID | [optional] 
**name** | **str** | Name of the client or provider | [optional] 
**taxcode** | **str** | Taxcode | [optional] 
**address** | **str** | Address | [optional] 
**address2** | **str** | Address 2 | [optional] 
**postalcode** | **str** | Postcode | [optional] 
**city** | **str** | City | [optional] 
**province** | **str** | Region/Province/County | [optional] 
**country** | **str** | Country | [optional] 

## Example

```python
from openapi_client.models.order_client import OrderClient

# TODO update the JSON string below
json = "{}"
# create an instance of OrderClient from a JSON string
order_client_instance = OrderClient.from_json(json)
# print the JSON string representation of the object
print(OrderClient.to_json())

# convert the object into a dict
order_client_dict = order_client_instance.to_dict()
# create an instance of OrderClient from a dict
order_client_from_dict = OrderClient.from_dict(order_client_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


