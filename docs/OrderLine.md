# OrderLine

A group of business terms providing information on individual Order lines.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**position** | **int** | position | [optional] 
**name** | **str** | Item name. | [optional] 
**description** | **str** | Item description. | [optional] 
**quantity** | **float** | Item quantity. | [optional] 
**unit_code** | **str** | Item quantity unit code. | [optional] 
**price** | **float** | The price of an item, exclusive of VAT,after subtracting item price discount. | [optional] 
**total_cost** | **float** | Price * Quantity | [optional] [readonly] 
**sellers_item_id** | **str** | Sellers item identifier. | [optional] 
**additional_item_properties** | **object** | Additional item properties. | [optional] [readonly] 
**standard_item_identification** | **str** | Standard item identification. | [optional] 
**item_document_reference** | **str** | Item document reference. | [optional] 
**delivery_date_start** | **date** | Order line delivery start date. | [optional] 
**delivery_date_end** | **date** | Order line delivery end date. | [optional] 
**note** | **str** | A note for an order line. | [optional] 

## Example

```python
from openapi_client.models.order_line import OrderLine

# TODO update the JSON string below
json = "{}"
# create an instance of OrderLine from a JSON string
order_line_instance = OrderLine.from_json(json)
# print the JSON string representation of the object
print(OrderLine.to_json())

# convert the object into a dict
order_line_dict = order_line_instance.to_dict()
# create an instance of OrderLine from a dict
order_line_from_dict = OrderLine.from_dict(order_line_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


