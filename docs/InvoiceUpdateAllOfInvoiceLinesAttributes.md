# InvoiceUpdateAllOfInvoiceLinesAttributes


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Unique identifier for the invoice line to update. Do not inform when creating a new line. | [optional] 
**position** | **int** | position | [optional] 
**quantity** | **float** | Invoiced quantity. The quantity of items (goods or services) that is charged in the Invoice line.  ID: &#x60;BT-129&#x60;  | 
**price** | **float** | The price of an item, exclusive of VAT,after subtracting item price discount.  ID: &#x60;BT-146&#x60;  | [optional] 
**description** | **str** | Item Name.  ID: &#x60;BT-153&#x60;  | [optional] 
**total_cost** | **float** | Price * Quantity | [optional] [readonly] 
**extension_amount** | **float** | Line net total amount (total_cost + charges - discounts)  ID: &#x60;BT-131&#x60;  | [optional] 
**unit** | **float** | * &#x60;1&#x60; - units * &#x60;2&#x60; - hours * &#x60;3&#x60; - kilograms * &#x60;4&#x60; - liters * &#x60;5&#x60;  - other * &#x60;6&#x60;  - days * &#x60;7&#x60;  - boxes * &#x60;8&#x60;  - trays * &#x60;9&#x60;  - barrels * &#x60;10&#x60; - bags * &#x60;11&#x60; - carboys * &#x60;12&#x60; - bottles * &#x60;15&#x60; - centiliters * &#x60;16&#x60; - centimeters * &#x60;17&#x60; - bins * &#x60;18&#x60; - dozens * &#x60;19&#x60; - cases * &#x60;21&#x60; - grams * &#x60;22&#x60; - kilometers * &#x60;23&#x60; - cans * &#x60;24&#x60; - bunches * &#x60;25&#x60; - meters * &#x60;26&#x60; - milimeters * &#x60;28&#x60; - packages * &#x60;30&#x60; - rolls * &#x60;31&#x60; - envelopes * &#x60;32&#x60; - tubs * &#x60;33&#x60; - cubicmeter * &#x60;34&#x60; - second * &#x60;35&#x60; - watt * &#x60;36&#x60; - squaremetre  | [optional] [default to 1]
**discount_amount** | **float** | Discount amount (null if discount is a percentage)  ID: &#x60;BT-136&#x60;  | [optional] 
**discount_percent** | **float** | Discount % (null if discount is an absolute amount). Invoice line allowance percentage. The percentage that may be used, in conjunction with the Invoice line allowance base amount, to calculate the Invoice line allowance amount.  ID: &#x60;BT-138&#x60;  | [optional] 
**discount_text** | **str** | Invoice line allowance reason. The reason for the Invoice line allowance, expressed as text.  ID: &#x60;BT-139&#x60;  | [optional] 
**charge_amount** | **float** | Charge amount. (null if charge is a percentage)  ID: &#x60;BT-141&#x60;  | [optional] 
**charge_percent** | **float** | Invoice line charge percentage. The percentage that may be used, in conjunction with the Invoice line charge base amount, to calculate Invoice line charge amount. (null if charge is an absolute amount)  ID: &#x60;BT-143&#x60;  | [optional] 
**charge_reason** | **str** | Invoice line charge reason. The reason for the Invoice line charge, expressed as text.  ID: &#x60;BT-144&#x60;  | [optional] 
**gross_amount** | **float** | total_cost + charges - discounts | [optional] [readonly] 
**taxes** | [**List[Tax]**](Tax.md) | Taxes | [optional] [readonly] 
**taxes_attributes** | [**List[Tax]**](Tax.md) | Taxes | [optional] 
**article_code** | **str** | Seller product ID. An identifier, assigned by the Seller, for the item.  ID: &#x60;BT-155&#x60;  | [optional] 
**article_code2** | **str** | Product ID. An item identifier based on a registered scheme.  ID: &#x60;BT-157&#x60;  | [optional] 
**article_code2_scheme** | **str** | Product ID Scheme.Item standard identifier identification scheme identifier. The identification scheme identifier of the Item standard identifier.  ID: &#x60;BT-157-1&#x60;  | [optional] 
**article_code_buyer** | **str** | Buyer product ID. An identifier, assigned by the Buyer, for the item.  ID: &#x60;BT-156&#x60;  | [optional] 
**classification_code** | **str** | Item Classification Code  ID: &#x60;BT-158&#x60;  | [optional] 
**classification_code_scheme** | **str** | Item Classification Code Scheme  ID: &#x60;BT-158-1&#x60;  | [optional] 
**item_origin_country** | **str** | Item Origin Country  ID: &#x60;BT-159&#x60;  | [optional] 
**client_reference** | **str** | Client reference. A textual value that specifies where to book the relevant data into the Buyer&#39;s financial accounts.  ID: &#x60;BT-133&#x60; Deprecated, use buyer_accounting_reference instead  | [optional] 
**buyer_accounting_reference** | **str** | A textual value that specifies where to book the relevant data into the Buyer&#39;s financial accounts.  ID: &#x60;BT-133&#x60;  | [optional] 
**delivery_note_date** | **date** | Dispatch advice date | [optional] 
**delivery_note_number** | **str** | Dispatch advice no | [optional] 
**file_reference** | **str** | Project Reference [FacturaE Only]  | [optional] 
**file_date** | **date** | Date of file [Facturae Only] Tag: FileDATE  | [optional] 
**invoicing_period_start** | **date** | Invoice line period start date. The date when the Invoice period for this Invoice line starts.  ID: &#x60;BT-134&#x60;  | [optional] 
**invoicing_period_end** | **date** | Invoice line period end date. The date when the Invoice period for this Invoice line ends.  ID: &#x60;BT-135&#x60;  | [optional] 
**issuer_transaction_reference** | **str** | Receiving advice | [optional] 
**issuer_transaction_date** | **date** | Date of issuer&#39;s operation [Facturae Only] Tag: IssuerTransactionDate  | [optional] 
**notes** | **str** | A description for an item.  ID: &#x60;BT-154&#x60;  | [optional] 
**ponumber** | **str** | Purchase Order Number. An identifier for an object on which the invoice line is based, given by the Seller.   ID: &#x60;BT-128&#x60;  | [optional] 
**receiver_transaction_date** | **date** | Date of recipient&#39;s operation [FacturaE Only]  | [optional] 
**receiver_contract_reference** | **str** | Assignment code | [optional] 
**receiver_contract_date** | **date** | Date of the recipient&#39;s contract [FacturaE Only]  | [optional] 
**sequence_number** | **str** | Sequence number. An identifier for a referenced line within a purchase order, issued by the Buyer.  ID: &#x60;BT-132&#x60;  | [optional] 
**contact_reference** | **str** | Accounting Cost  ID: &#x60;BT-133&#x60;  | [optional] 
**receipt_reference** | [**InvoiceLineReceiptReference**](InvoiceLineReceiptReference.md) |  | [optional] 
**additional_item_properties_attributes** | [**List[AdditionalItemProperty]**](AdditionalItemProperty.md) |  | [optional] 
**additional_item_properties** | [**List[AdditionalItemProperty]**](AdditionalItemProperty.md) |  | [optional] [readonly] 
**destroy** | **int** | Marks an existing invoice line for deletion.  To delete a line, set this field to &#x60;1&#x60; and provide the &#x60;id&#x60; field. If the &#x60;id&#x60; field is missing or not provided, the deletion will not occur. If set to &#x60;0&#x60; or null, no action is taken.  | [optional] 

## Example

```python
from openapi_client.models.invoice_update_all_of_invoice_lines_attributes import InvoiceUpdateAllOfInvoiceLinesAttributes

# TODO update the JSON string below
json = "{}"
# create an instance of InvoiceUpdateAllOfInvoiceLinesAttributes from a JSON string
invoice_update_all_of_invoice_lines_attributes_instance = InvoiceUpdateAllOfInvoiceLinesAttributes.from_json(json)
# print the JSON string representation of the object
print(InvoiceUpdateAllOfInvoiceLinesAttributes.to_json())

# convert the object into a dict
invoice_update_all_of_invoice_lines_attributes_dict = invoice_update_all_of_invoice_lines_attributes_instance.to_dict()
# create an instance of InvoiceUpdateAllOfInvoiceLinesAttributes from a dict
invoice_update_all_of_invoice_lines_attributes_from_dict = InvoiceUpdateAllOfInvoiceLinesAttributes.from_dict(invoice_update_all_of_invoice_lines_attributes_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


