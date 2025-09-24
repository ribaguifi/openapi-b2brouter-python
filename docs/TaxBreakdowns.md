# TaxBreakdowns

Represents a TaxBreakdown, referred to as \"Desglose\" in the VeriFactu system. A TaxBreakdown contains all the detailed information about the tax category applied to a specific operation. It includes the tax base, the tax amount, and other relevant information necessary for tax reporting. 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | An internal identifier that is unique to each **Tax Breakdown** within B2Brouter.  | [optional] [readonly] 
**kind** | **str** |  | [optional] 
**var_date** | **date** |  | [optional] 
**name** | **str** |  | [optional] 
**currency** | **str** |  | [optional] 
**original_currency** | **str** |  | [optional] 
**category** | **str** | Taxes categories  * &#x60;E&#x60; - Exempt  * &#x60;NS&#x60; - NotSubject  * &#x60;Z&#x60; - ZeroRated  * &#x60;S&#x60; - Standard  * &#x60;H&#x60; - High Rate  * &#x60;AA&#x60; - Low Rate  * &#x60;AAA&#x60; - Super Low Rate  * &#x60;AE&#x60; - Reverse  * &#x60;G&#x60; - Free export item, VAT not charged  * &#x60;O&#x60; - Services outside scope of tax  * &#x60;K&#x60; - VAT exempt for EEA intra-community supply of goods and services  | [optional] 
**special_regime_key** | **str** | VAT regime key and operations with tax significance.  - [VeriFactu codes](https://developer.b2brouter.net/docs/verifactu#special-regime-key-codes). - TicketBAI codes: &#x60;01&#x60;,&#x60;02&#x60;,&#x60;03&#x60;,&#x60;04&#x60;,&#x60;05&#x60;,&#x60;06&#x60;,&#x60;07&#x60;,&#x60;08&#x60;,&#x60;09&#x60;,&#x60;10&#x60;,&#x60;11&#x60;,&#x60;14&#x60;,&#x60;15&#x60;,&#x60;17&#x60;,&#x60;18&#x60;,&#x60;19&#x60;,&#x60;51&#x60;,&#x60;52&#x60;,&#x60;53&#x60;,&#x60;54&#x60;.  | [optional] 
**non_exempt** | **bool** |  | [optional] 
**non_exemption_code** | **str** | Reason code for No Exempt.  [VeriFactu codes](https://developer.b2brouter.net/docs/verifactu#non-exemption-codes)  | [optional] 
**no_subject** | **bool** |  | [optional] [default to False]
**no_subject_code** | **str** | Reason code for No Suject.  - [VeriFactu codes](https://developer.b2brouter.net/docs/verifactu#non-subject-codes) - TicketBAI codes: &#x60;OT&#x60;, &#x60;RL&#x60;, &#x60;IE&#x60;, &#x60;VT&#x60;.  This field is required when &#x60;no_subject&#x60; is set to true.  | [optional] 
**exempt** | **bool** |  | [optional] 
**exemption_code** | **str** | Reason code for VAT Exemption.  [VeriFactu and TicketBAI codes](https://developer.b2brouter.net/docs/verifactu#exemption-codes).  This field is required when &#x60;exempt&#x60; is set to true.  | [optional] 
**kind_equivalence_surcharge** | **str** |  | [optional] 
**scope** | **str** |  | [optional] 
**type_operation** | **str** |  | [optional] 
**amend** | **bool** |  | [optional] 
**withheld** | **bool** |  | [optional] [default to False]
**investment_good** | **bool** |  | [optional] [default to False]
**comment** | **str** |  | [optional] 
**percent** | **float** |  | [optional] 
**taxable_base** | **float** |  | [optional] 
**tax_amount** | **float** |  | [optional] 
**tax_amount_equivalence_surcharge** | **float** |  | [optional] 
**taxable_base_at_cost** | **float** |  | [optional] 

## Example

```python
from openapi_client.models.tax_breakdowns import TaxBreakdowns

# TODO update the JSON string below
json = "{}"
# create an instance of TaxBreakdowns from a JSON string
tax_breakdowns_instance = TaxBreakdowns.from_json(json)
# print the JSON string representation of the object
print(TaxBreakdowns.to_json())

# convert the object into a dict
tax_breakdowns_dict = tax_breakdowns_instance.to_dict()
# create an instance of TaxBreakdowns from a dict
tax_breakdowns_from_dict = TaxBreakdowns.from_dict(tax_breakdowns_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


