# NewCreateTaxReportRequestTaxReport


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | An internal identifier that is unique to each **Tax report** within B2Brouter.  | [optional] 
**type** | **str** |  | [optional] 
**invoice_id** | **int** | An internal identifier that is unique to each **Invoice** within B2Brouter.  | [optional] 
**state** | **str** | States for a Tax Report:   * &#x60;new&#x60; - The TaxReport is created and validated, ready for further actions.   * &#x60;processing&#x60; - Initial state of a TaxReport. The report is being signed and validated.   * &#x60;sined&#x60; - The report is signed and validated and ready for transmission.   * &#x60;sending&#x60; - The report is in the queue for transmission.   * &#x60;sent&#x60;  - The report was successfully transmitted.   * &#x60;registered&#x60; - The TaxReport has been registered by the Tax Authority.   * &#x60;error&#x60; - There was an error during submission, or it was rejected by the Tax Authority.   * &#x60;invalid&#x60; - The report failed validation checks.  | [optional] [readonly] 
**qr** | **str** | The QR code codified in base64 of the tax report.  | [optional] 
**xml_base64** | **str** | The XML representation of the tax report codified in base64.  | [optional] 
**identifier** | **str** | Unique identifier for the tax report, usually assigned or provided by the Tax Authority. In the case of Verifactu, this field contains the URL hosted by the AEAT that allows the Buyer to check that the invoice has been properly submitted to the TA.  | [optional] 
**fingerprint** | **str** | The unique hash that identifies the tax report.  | [optional] 
**previous_id** | **int** | Internal identifier of the **Tax report** in the previous link of the chain.  | [optional] 
**sent_at** | **datetime** |  | [optional] [readonly] 
**digested_at** | **datetime** |  | [optional] [readonly] 
**created_at** | **datetime** |  | [optional] [readonly] 
**updated_at** | **datetime** |  | [optional] [readonly] 
**label** | **str** |  | [optional] 
**has_errors** | **bool** | Indicates if there are any errors in the report. | [optional] 
**has_warnings** | **bool** | Indicates if there are any warnings in the report. | [optional] 
**from_net** | **str** |  | [optional] 
**from_net_id** | **str** |  | [optional] 
**to_net** | **str** |  | [optional] 
**to_net_id** | **str** |  | [optional] 
**ledger_id** | **int** | An internal identifier that is unique to each **Ledger** within B2Brouter.  | [optional] [readonly] 
**tax_report_setting_id** | **int** |  | [optional] 
**document_type_code** | **str** |  | [optional] 
**transport_type_code** | **str** |  | [optional] 
**annulled_by_id** | **int** |  | [optional] 
**generation_timestamp** | **datetime** |  | [optional] 
**tax_point_date** | **str** |  | [optional] 
**chained_at** | **str** |  | [optional] 
**invoice_date** | **date** |  | [optional] 
**invoice_number** | **str** |  | [optional] 
**invoice_series_code** | **str** |  | [optional] 
**fiscal_year** | **int** |  | [optional] 
**fiscal_period** | **int** |  | [optional] 
**amended_number** | **str** |  | [optional] 
**amended_series_code** | **str** |  | [optional] 
**amended_date** | **str** |  | [optional] 
**amended_line_extension** | **float** |  | [optional] 
**amended_tax_amount** | **float** |  | [optional] 
**amended_tax_exclusive** | **float** |  | [optional] 
**amended_tax_inclusive** | **float** |  | [optional] 
**amended_charge_total** | **float** |  | [optional] 
**amended_payable** | **float** |  | [optional] 
**amended_tax_amount_equivalence_surcharge** | **float** |  | [optional] 
**amend_type** | **str** |  | [optional] 
**invoice_type_code** | **str** | [Verifactu and TicketBAI codes](https://developer.b2brouter.net/docs/verifactu#invoice-type-codes)  | [optional] 
**special_regime_key** | **str** | Special regime key. This is only used when creating TicketBAI Tax Reports. | [optional] 
**special_regime_key_additional** | **str** | Special regime key additional. This is only used when creating TicketBAI Tax Reports. | [optional] 
**type_operation** | **str** | Type of operation. This is only used when creating TicketBAI Tax Reports. | [optional] 
**operation_type** | **str** |  | [optional] 
**external_reference** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**annullation** | **bool** |  | [optional] [default to False]
**correction** | **bool** |  | [optional] 
**ticket** | **bool** |  | [optional] 
**issued_by_third_party_or_receiver** | **bool** |  | [optional] 
**customer_party_name** | **str** |  | [optional] 
**customer_party_id** | **str** |  | [optional] 
**customer_party_scheme** | **str** |  | [optional] 
**customer_party_tax_id** | **str** |  | [optional] 
**customer_party_tax_scheme** | **str** |  | [optional] 
**customer_party_country** | **str** |  | [optional] 
**customer_party_postalcode** | **str** | Customer party postal code. This is only used when creating TicketBAI Tax Reports. | [optional] 
**customer_party_address** | **str** | Customer party address. This is only used when creating TicketBAI Tax Reports. | [optional] 
**customer_party_endpoint_id** | **str** |  | [optional] 
**supplier_party_name** | **str** |  | [optional] [readonly] 
**supplier_party_id** | **str** |  | [optional] [readonly] 
**supplier_party_scheme** | **str** |  | [optional] [readonly] 
**supplier_party_tax_id** | **str** |  | [optional] [readonly] 
**supplier_party_tax_scheme** | **str** |  | [optional] [readonly] 
**supplier_party_country** | **str** |  | [optional] [readonly] 
**supplier_party_endpoint_id** | **str** |  | [optional] [readonly] 
**third_party_name** | **str** |  | [optional] [readonly] 
**third_party_id** | **str** |  | [optional] [readonly] 
**third_party_scheme** | **str** |  | [optional] [readonly] 
**third_party_tax_id** | **str** |  | [optional] [readonly] 
**third_party_tax_scheme** | **str** |  | [optional] [readonly] 
**third_party_country** | **str** |  | [optional] [readonly] 
**third_party_endpoint_id** | **str** |  | [optional] [readonly] 
**line_extension_amount** | **float** |  | [optional] 
**tax_amount** | **float** |  | [optional] 
**tax_amount_withheld** | **float** | Tax amount withheld. This is only used when creating TicketBAI Tax Reports. | [optional] 
**tax_exclusive_amount** | **float** |  | [optional] 
**tax_inclusive_amount** | **float** |  | [optional] 
**charge_total** | **float** |  | [optional] 
**payable_amount** | **float** |  | [optional] 
**tax_amount_equivalence_surcharge** | **float** |  | [optional] 
**currency** | **str** |  | [optional] 
**original_currency** | **str** |  | [optional] 
**previously_refused** | **str** | Specific of Verifactu | [optional] 
**simplified_art7273** | **str** | Specific of Verifactu | [optional] 
**macrodata** | **str** | Specific of Verifactu | [optional] 
**coupon** | **str** | Specific of Verifactu | [optional] 
**tax_breakdowns** | [**List[TaxBreakdowns]**](TaxBreakdowns.md) | One or more tax breakdowns (\&quot;Desglose IVA\&quot; in Verifactu) | [optional] 
**tax_report_lines** | [**List[TaxReportLine]**](TaxReportLine.md) | One or more tax report lines. This is only used when creating TicketBAI Tax Reports. | [optional] 

## Example

```python
from openapi_client.models.new_create_tax_report_request_tax_report import NewCreateTaxReportRequestTaxReport

# TODO update the JSON string below
json = "{}"
# create an instance of NewCreateTaxReportRequestTaxReport from a JSON string
new_create_tax_report_request_tax_report_instance = NewCreateTaxReportRequestTaxReport.from_json(json)
# print the JSON string representation of the object
print(NewCreateTaxReportRequestTaxReport.to_json())

# convert the object into a dict
new_create_tax_report_request_tax_report_dict = new_create_tax_report_request_tax_report_instance.to_dict()
# create an instance of NewCreateTaxReportRequestTaxReport from a dict
new_create_tax_report_request_tax_report_from_dict = NewCreateTaxReportRequestTaxReport.from_dict(new_create_tax_report_request_tax_report_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


