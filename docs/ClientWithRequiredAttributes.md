# ClientWithRequiredAttributes


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Internal ID | [optional] [readonly] 
**taxcode** | **str** | TaxCode. The Buyer&#39;s VAT identifier (also known as Buyer VAT identification number). Can be prefixed by a scheme code followed by a colon.  ID: &#x60;BT-48&#x60;  | 
**tin_scheme** | **str** | The scheme identifier of the Tax Identifier Number. You can get all schemes codes using the **Schemes** endpoint in Code lists section (&#x60;/users/schemes.{format}&#x60;).  | [optional] 
**tin_value** | **str** | Tax Identifier Number | [optional] 
**name** | **str** | Name | 
**email** | **str** | Email | [optional] 
**phone** | **str** | Phone | [optional] 
**website** | **str** | Website | [optional] 
**address** | **str** | Address | [optional] 
**address2** | **str** | Address 2 | [optional] 
**postalcode** | **str** | Postcode | [optional] 
**city** | **str** | City | [optional] 
**province** | **str** | Region/Province/County | [optional] 
**country** | **str** | Country | 
**language** | **str** | Contact language. It should be a language available inside B2Brouter.  You can check all available languages  using the **Languages** endpoint in Code lists section (&#x60;/users/languages.json&#x60;)  | [optional] [default to 'en']
**currency** | **str** | Default currency for the electronic documents related to this contact. You can check all supported currencies using the **Currencies** endpoint in Code lists section (&#x60;/users/currencies.json&#x60;)  | [optional] 
**is_client** | **bool** | Indicates if the contact is a client for your organisation | [optional] [default to True]
**is_provider** | **bool** | Indicates if the contact is a provider for your organisation | [optional] [default to False]
**invoice_format** | **str** | Method for sending invoices. Now can be used the combination of fields &#x60;transport_type_code&#x60; and &#x60;document_type_code&#x60; | [optional] 
**transport_type** | **str** | An internal identifier that is unique to each **Transport Type** within B2Brouter.&lt;br&gt; You can get all valid transport type codes using the **Transport Types** endpoint in Code lists section (&#x60;/users/transport_types.{format}&#x60;).  | [optional] [readonly] 
**document_type** | **str** | An internal identifier that is unique to each **Document Type** within B2Brouter.&lt;br&gt; You can get all valid document type codes using the **Document Types** endpoint in Code lists section (&#x60;/users/document_types.{format}&#x60;).  | [optional] [readonly] 
**transport_type_code** | **str** | An internal identifier that is unique to each **Transport Type** within B2Brouter.&lt;br&gt; You can get all valid transport type codes using the **Transport Types** endpoint in Code lists section (&#x60;/users/transport_types.{format}&#x60;).  | [optional] 
**document_type_code** | **str** | An internal identifier that is unique to each **Document Type** within B2Brouter.&lt;br&gt; You can get all valid document type codes using the **Document Types** endpoint in Code lists section (&#x60;/users/document_types.{format}&#x60;).  | [optional] 
**cin_value** | **str** | Company Identifier Number | [optional] 
**cin_scheme** | **str** | The scheme identifier of Company Identifier Number (not a tax identifier number). You can get all schemes codes using the **Schemes* endpoint in Code lists section (&#x60;/users/schemes.{format}&#x60;).  | [optional] 
**pin_value** | **str** | Peppol Identifier Number, identifies the Buyer&#39;s electronic address to which the invoice is delivered.  | [optional] 
**pin_scheme** | **str** | The identification scheme identifier of the Buyer electronic address.  You can get all schemes codes using the **Schemes* endpoint in Code lists section (&#x60;/users/schemes.{format}&#x60;). The value has to be in EAS code list https://docs.peppol.eu/poacc/billing/3.0/codelist/eas/  | [optional] 
**party_identification** | **str** | Seller/Buyer identifier  ID: &#x60;BT-29&#x60; if Contact is a Seller ID: &#x60;BT-46&#x60; if Contact is a Buyer  | [optional] 
**bank_account** | **str** | Bank account number Use the &#x60;bank_account_number&#x60; field instead.  | [optional] 
**bank_account_number** | **str** | Contact&#39;s bank account number (do not specify if IBAN + BIC is used) | [optional] 
**iban** | **str** | Contact&#39;s IBAN (International Bank Account Number) | [optional] 
**bic** | **str** | Contact&#39;s BIC (Bank Identifier Code) | [optional] 
**bank_account_id** | **int** | Internal Bank Account ID used to link the bank account configured for your account, where the contact deposits payments to you. | [optional] 
**payment_method** | **int** | Payment method  * &#x60;1&#x60; - Cash  * &#x60;2&#x60; - Direct debit  * &#x60;3&#x60; - Hold  * &#x60;4&#x60; - Bank transfer  * &#x60;7&#x60; - Awarded contract  * &#x60;10&#x60; - Promissory note  * &#x60;11&#x60; - Cheque  * &#x60;12&#x60; - Reposition  * &#x60;13&#x60; - Other  * &#x60;14&#x60; - Compensation  * &#x60;15&#x60; - Payment by postgiro  * &#x60;17&#x60; - Bank cheque  * &#x60;19&#x60; - Bank card  * &#x60;31&#x60; - Debit transfer  * &#x60;54&#x60; - Credit card  * &#x60;56&#x60; - Bank giro  * &#x60;58&#x60; - SEPA bank transfer (SCT)  * &#x60;59&#x60; - SEPA Direct Debit (SDD)  * &#x60;101&#x60; - GIRO  * &#x60;102&#x60; - PayNow Corporate  | [optional] 
**payment_method_text** | **str** | Payment method. The means, expressed as text, for how a payment is expected to be or has been settled. | [optional] 
**payment_reminder_days** | **int** | payment_reminder_days | [optional] 
**terms** | **str** | Term * &#x60;custom&#x60; - Custom * &#x60;0&#x60; - Upon Receipt * &#x60;15&#x60; - 15 days * &#x60;30&#x60; - 30 days * &#x60;60&#x60; - 60 days * &#x60;90&#x60; - 90 days * &#x60;120&#x60; - 120 days * &#x60;0m-1&#x60; - Last day this month * &#x60;1m-1&#x60; - Last day next month * &#x60;1m1&#x60; - 1st day next month * &#x60;2m1&#x60; - 1st day in two months * &#x60;1m15&#x60; - 15th day next month * &#x60;1m20&#x60; - 20th day next month * &#x60;1m10&#x60; - 10th day next month  | [optional] [default to 'custom']
**sepa_type** | **str** | SEPA payments type | [optional] 
**company_identifier** | **str** |  | [optional] 
**department** | **str** | Department | [optional] 
**description** | **str** | Description | [optional] 
**contact_person** | **str** | Contact person | [optional] 
**edi_code** | **str** | EDI Code | [optional] 
**payer_edi_code** | **str** | Payer EDI | [optional] 
**buyer_edi_code** | **str** | Buyer EDI | [optional] 
**destination_edi_code** | **str** | Delivery party EDI | [optional] 
**receiver_edi_code** | **str** | Receiver EDI | [optional] 
**public_sector** | **bool** | Indicates if the contact is a public administration | [optional] [default to False]
**notes** | **str** | Notes | [optional] 
**brd_additional_data** | **str** | Additional data | [optional] 
**vat_payability** | **str** | VAT collection  * &#x60;I&#x60; - Immediate  * &#x60;D&#x60; - Deferred  * &#x60;S&#x60; - Party  | [optional] 
**posta_elettronica_certificata** | **str** | Posta Elettronica Certificata. Now is used the field &#x60;certified_email&#x60; | [optional] 
**certified_email** | **str** | Used as the PEC (Posta Elettronica Certificata) address to send invoice through SDI.  A certified email guarantees legal certainty of the sender’s identity, of the date and time of sending and receiving the email, and of its content.  | [optional] 
**codice_destinatario** | **str** | Codice Destinatario. Now is used the field &#x60;recipient_code&#x60;. | [optional] 
**recipient_code** | **str** | The recipient code is a 7-digit alphanumeric code that represents the telematic address of the electronic invoice receiver and is assigned by the SDI (Interchange System).  | [optional] 
**integration_code** | **str** | Internal code of the client in the ERP.  It is used by B2Brouter in the integration process to assign the document to this customer  | [optional] 
**routing_codes** | [**ClientRoutingCodes**](ClientRoutingCodes.md) |  | [optional] 
**created_at** | **datetime** | Date and time when the client record was created | [optional] [readonly] 
**updated_at** | **datetime** | Date and time when the client record was last updated | [optional] [readonly] 

## Example

```python
from openapi_client.models.client_with_required_attributes import ClientWithRequiredAttributes

# TODO update the JSON string below
json = "{}"
# create an instance of ClientWithRequiredAttributes from a JSON string
client_with_required_attributes_instance = ClientWithRequiredAttributes.from_json(json)
# print the JSON string representation of the object
print(ClientWithRequiredAttributes.to_json())

# convert the object into a dict
client_with_required_attributes_dict = client_with_required_attributes_instance.to_dict()
# create an instance of ClientWithRequiredAttributes from a dict
client_with_required_attributes_from_dict = ClientWithRequiredAttributes.from_dict(client_with_required_attributes_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


