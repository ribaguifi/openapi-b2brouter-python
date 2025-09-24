# OrderAccountingParty

Represents an accounting party as an object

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
from openapi_client.models.order_accounting_party import OrderAccountingParty

# TODO update the JSON string below
json = "{}"
# create an instance of OrderAccountingParty from a JSON string
order_accounting_party_instance = OrderAccountingParty.from_json(json)
# print the JSON string representation of the object
print(OrderAccountingParty.to_json())

# convert the object into a dict
order_accounting_party_dict = order_accounting_party_instance.to_dict()
# create an instance of OrderAccountingParty from a dict
order_accounting_party_from_dict = OrderAccountingParty.from_dict(order_accounting_party_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


