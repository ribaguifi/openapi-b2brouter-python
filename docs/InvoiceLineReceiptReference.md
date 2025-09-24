# InvoiceLineReceiptReference

The information about the referenced Receipt. Used only in FatturaPA exportation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**identifier** | **str** | The alphanumeric identifier of the receipt (or of the RT/server RT). | [optional] 
**number** | **int** | The progressive number of the receipt (or of the receipt or of the commercial commercial document). | [optional] 
**var_date** | **date** | The date of the receipt. | [optional] 

## Example

```python
from openapi_client.models.invoice_line_receipt_reference import InvoiceLineReceiptReference

# TODO update the JSON string below
json = "{}"
# create an instance of InvoiceLineReceiptReference from a JSON string
invoice_line_receipt_reference_instance = InvoiceLineReceiptReference.from_json(json)
# print the JSON string representation of the object
print(InvoiceLineReceiptReference.to_json())

# convert the object into a dict
invoice_line_receipt_reference_dict = invoice_line_receipt_reference_instance.to_dict()
# create an instance of InvoiceLineReceiptReference from a dict
invoice_line_receipt_reference_from_dict = InvoiceLineReceiptReference.from_dict(invoice_line_receipt_reference_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


