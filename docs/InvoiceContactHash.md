# InvoiceContactHash

Represents a client as an object

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Client ID | [optional] [readonly] 
**name** | **str** | The full name of the Buyer.  ID: &#x60;BT-44&#x60;  | [optional] 
**taxcode** | **str** | TaxCode. The Buyer&#39;s VAT identifier (also known as Buyer VAT identification number). Can be prefixed by a scheme code followed by a colon.  ID: &#x60;BT-48&#x60;  | [optional] 
**tin_scheme** | **str** | The scheme identifier of the Tax Identifier Number. You can get all schemes codes using the **Schemes** endpoint in Code lists section (&#x60;/users/schemes.{format}&#x60;).  | [optional] 
**tin_value** | **str** | Tax Identifier Number | [optional] 
**cin_scheme** | **str** | The scheme identifier of Company Identifier Number (not a tax identifier number). You can get all schemes codes using the **Schemes* endpoint in Code lists section (&#x60;/users/schemes.{format}&#x60;).  | [optional] 
**cin_value** | **str** | Company Identifier Number | [optional] 
**address** | **str** | The main address line in an address.  ID: &#x60;BT-50&#x60;  | [optional] 
**address2** | **str** | An additional address line in an address that can be used to give further details supplementing the main line.  ID: &#x60;BT-51&#x60;  | [optional] 
**postalcode** | **str** | The identifier for an addressable group of properties according to the relevant postal service.  ID: &#x60;BT-53&#x60;  | [optional] 
**city** | **str** | The common name of the city, town or village,where the Buyer&#39;s address is located.  ID: &#x60;BT-52&#x60;  | [optional] 
**province** | **str** | The  subdivision  of  a  country.  ID: &#x60;BT-54&#x60;  | [optional] 
**country** | **str** | Country | [optional] 
**email** | **str** | An e-mail address for the contact point.  ID: &#x60;BT-58&#x60;  | [optional] 
**pin_value** | **str** | Peppol Identifier Number, identifies the Buyer&#39;s electronic address to which the invoice is delivered.  ID: &#x60;BT-49&#x60;  | [optional] 
**pin_scheme** | **str** | The identification scheme identifier of the Buyer electronic address.  You can get all schemes codes using the **Schemes* endpoint in Code lists section (&#x60;/users/schemes.{format}&#x60;). The value has to be in EAS code list https://docs.peppol.eu/poacc/billing/3.0/codelist/eas/  | [optional] 
**party_identification** | **str** | Seller/Buyer identifier  ID: &#x60;BT-29&#x60; if Contact is a Seller (Invoice is a Received Invoice) ID: &#x60;BT-46&#x60; if Contact is a Buyer (Invoice is an Issued Invoice)  | [optional] 

## Example

```python
from openapi_client.models.invoice_contact_hash import InvoiceContactHash

# TODO update the JSON string below
json = "{}"
# create an instance of InvoiceContactHash from a JSON string
invoice_contact_hash_instance = InvoiceContactHash.from_json(json)
# print the JSON string representation of the object
print(InvoiceContactHash.to_json())

# convert the object into a dict
invoice_contact_hash_dict = invoice_contact_hash_instance.to_dict()
# create an instance of InvoiceContactHash from a dict
invoice_contact_hash_from_dict = InvoiceContactHash.from_dict(invoice_contact_hash_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


