# Order

Represents an order as an object

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Unique identifier of the **Order** in B2Brouter. | [optional] [readonly] 
**project** | [**OrderProject**](OrderProject.md) |  | [optional] 
**company** | [**InvoiceReducedClient**](InvoiceReducedClient.md) |  | [optional] 
**client** | [**OrderClient**](OrderClient.md) |  | [optional] 
**accounting_party** | [**OrderAccountingParty**](OrderAccountingParty.md) |  | [optional] 
**number** | **str** | A unique identification of the Order.  | [optional] 
**issue_datetime** | **str** | A datetime when the order was issued. | [optional] [readonly] 
**currency** | **str** | The currency in which all Invoice amounts are given, except for the Total VAT amount in accounting currency. | [optional] 
**validity_start** | **date** | Validity start | [optional] 
**validity_end** | **date** | Validity end | [optional] 
**contract** | **str** | Contract | [optional] 
**type_code** | **str** | Type code | [optional] 
**state** | **str** | State of order | [optional] 
**is_confirmation** | **bool** | Is confirmation | [optional] [default to False]
**anticipated_amount_in_cents** | **int** | Anticipated amount in cents. | [optional] [readonly] 
**invoice_id** | **int** | A unique internal identifier of the Invoice in B2Brouter. | [optional] [readonly] 
**delivery_date_start** | **date** | Delivery date start | [optional] 
**delivery_date_end** | **date** | Delivery date end | [optional] 
**delivery_address** | **str** | Delivery address 1 | [optional] 
**delivery_address2** | **str** | Delivery address 2 | [optional] 
**delivery_address3** | **str** | Delivery address 3 | [optional] 
**delivery_city** | **str** | Delivery city | [optional] 
**delivery_postalcode** | **str** | Delivery postal code | [optional] 
**delivery_province** | **str** | Region/Province/County | [optional] 
**delivery_country** | **str** | Delivery country | [optional] 
**delivery_party_id** | **str** | Delivery party id | [optional] 
**delivery_party_scheme** | **str** | Delivery party scheme | [optional] 
**delivery_party_name** | **str** | Delivery party name | [optional] 
**delivery_location_id** | **str** | Delivery location id | [optional] 
**delivery_location_name** | **str** | Delivery location name | [optional] 
**originator_id** | **str** | Originator id | [optional] 
**originator_name** | **str** | Originator name | [optional] 
**buyer_contact_name** | **str** | Buyer contac name | [optional] 
**buyer_contact_phone** | **str** | Phone | [optional] 
**buyer_contact_email** | **str** | Email | [optional] 
**notes** | **str** |  | [optional] 
**order_format** | **str** |  | [optional] 
**additional_document_references** | **object** | Additional Order references. | [optional] [readonly] 
**order_lines** | [**List[OrderLine]**](OrderLine.md) | A group of business terms providing information on individual order lines.  | [optional] [readonly] 
**attachments** | [**List[OrderAttachmentsInner]**](OrderAttachmentsInner.md) | A group of business terms providing information on attachments.  | [optional] [readonly] 
**created_at** | **str** | A datetime when the object was created in B2Brouter. | [optional] [readonly] 
**updated_at** | **str** | A datetime of the last time the invoice was updated. | [optional] [readonly] 

## Example

```python
from openapi_client.models.order import Order

# TODO update the JSON string below
json = "{}"
# create an instance of Order from a JSON string
order_instance = Order.from_json(json)
# print the JSON string representation of the object
print(Order.to_json())

# convert the object into a dict
order_dict = order_instance.to_dict()
# create an instance of Order from a dict
order_from_dict = Order.from_dict(order_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


