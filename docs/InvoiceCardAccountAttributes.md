# InvoiceCardAccountAttributes

Represents the card account of the customer party.  Use this field to create the card account for this invoice. 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | A unique identifier for this CardAccount across all the system. | [optional] [readonly] 
**account_number** | **str** | The Primary Account Number (PAN) of the card used for payment. In accordance with card payments security standards,  an invoice should never include a full card primary account number.  At the moment PCI Security Standards Council has defined that the first 6 digits and last 4 digits  are the maximum number of digits to be shown. ID: &#x60;BT-87&#x60;  | 
**holder_name** | **str** | The name of the payment card holder. ID: &#x60;BT-88&#x60;  | [optional] 
**network** | **str** | Card Network identifier, such as VISA, American Express, Master Card. | [optional] 

## Example

```python
from openapi_client.models.invoice_card_account_attributes import InvoiceCardAccountAttributes

# TODO update the JSON string below
json = "{}"
# create an instance of InvoiceCardAccountAttributes from a JSON string
invoice_card_account_attributes_instance = InvoiceCardAccountAttributes.from_json(json)
# print the JSON string representation of the object
print(InvoiceCardAccountAttributes.to_json())

# convert the object into a dict
invoice_card_account_attributes_dict = invoice_card_account_attributes_instance.to_dict()
# create an instance of InvoiceCardAccountAttributes from a dict
invoice_card_account_attributes_from_dict = InvoiceCardAccountAttributes.from_dict(invoice_card_account_attributes_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


