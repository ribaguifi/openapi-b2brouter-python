# GetAccounts200ResponseAccountsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **float** | The id of the account at B2brouter | [optional] [readonly] 
**tin_value** | **str** | The Tax Identification Number (TIN) of the account. | [optional] 
**tin_scheme** | **int** | The TIN Scheme for the Tax Identification Number of the account. You can get all schemes codes using the *Schemes* endpoint. By default Main TIN Scheme of the country will be used.  | [optional] 
**cin_value** | **str** | The Company Identification Number (CIN) of the account. | [optional] 
**cin_scheme** | **int** | The scheme for the Company Identification Number of the account. You can get all schemes codes using the *Schemes* endpoint where taxcode&#x3D;false. If cin_value is provided, cin_scheme is required.  | [optional] 
**name** | **str** | The name of the account. | [optional] 
**address** | **str** | The street address of the account. | [optional] 
**address2** | **str** | An additional address line in an address that can be used to give further details supplementing the main line. | [optional] 
**city** | **str** | The city of the account. | [optional] 
**postalcode** | **str** | The postal code of the account. Zip code for USA and Canada. | [optional] 
**province** | **str** | The province of the account. | [optional] 
**country** | **str** | The country which the company belongs. Use ISO 3166-1 alpha-2 codes. | [optional] [default to 'es']
**currency** | **str** | The currency used by the account. | [optional] 
**contact_person** | **str** | The contact person of the account. | [optional] 
**email** | **str** | Email of the person who will receive notifications. | [optional] 
**phone** | **str** | The phone number of the account. | [optional] 
**rounding_method** | **str** | Roundings (only for imported invoices)  * &#x60;half_up&#x60; - Round half up  * &#x60;bankers&#x60; - Bank rounding  * &#x60;truncate&#x60; - Truncate decimals  | [optional] [default to 'half_up']
**round_before_sum** | **bool** | Round before sum (only for imported invoices) | [optional] [default to False]
**apply_taxes_per_line** | **bool** | Apply taxes per line | [optional] [default to False]
**transport_type_code** | **str** | Code that sets the default transport channel (e.g., “peppol”, “email”) to be used for new contacts or for invoices sent without an explicitly assigned transport. | [optional] 
**document_type_code** | **str** | Code that defines the default document format (e.g., “xml.ubl.invoice.bis3”, “pdf.invoice”) to be applied for new contacts or for invoices without a specified document type. | [optional] 
**registered_for_empl_tax** | **bool** | Indicates whether the seller is approved for F-tax (F-skatt), a Swedish tax status. If true, invoices generated will include the text \&quot;GODKÄND FÖR F-SKATT\&quot; in compliance with PEPPOL rule SE-R-005. This setting applies only to accounts based in Sweden (country &#x3D; &#39;se&#39;).  | [optional] [default to False]
**prefer_xslt_pdf** | **bool** | Indicates whether the company prefers to generate PDFs using the XSLT method when the source document is XML. This ensures that all original data is preserved and no amounts are altered. The XSLT method is only available for certain formats and languages; if not supported, the standard PDF generation method will be used.  | [optional] [default to False]
**has_logo** | **bool** | Indicates if the account has a logo configured | [optional] [readonly] [default to False]
**archived** | **bool** | It means if the account is archived | [optional] [readonly] 
**created_at** | **datetime** | Date when the account was created | [optional] [readonly] 
**updated_at** | **datetime** | Date when the account was last updated | [optional] [readonly] 
**transactions_count** | **int** | The transactions the account has made during the current period | [optional] [readonly] 
**transactions_count_previous_period** | **int** | The transactions the account has made in the past period | [optional] [readonly] 
**transactions_limit** | **int** | The number of transactions available for the current product | [optional] [readonly] 

## Example

```python
from openapi_client.models.get_accounts200_response_accounts_inner import GetAccounts200ResponseAccountsInner

# TODO update the JSON string below
json = "{}"
# create an instance of GetAccounts200ResponseAccountsInner from a JSON string
get_accounts200_response_accounts_inner_instance = GetAccounts200ResponseAccountsInner.from_json(json)
# print the JSON string representation of the object
print(GetAccounts200ResponseAccountsInner.to_json())

# convert the object into a dict
get_accounts200_response_accounts_inner_dict = get_accounts200_response_accounts_inner_instance.to_dict()
# create an instance of GetAccounts200ResponseAccountsInner from a dict
get_accounts200_response_accounts_inner_from_dict = GetAccounts200ResponseAccountsInner.from_dict(get_accounts200_response_accounts_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


