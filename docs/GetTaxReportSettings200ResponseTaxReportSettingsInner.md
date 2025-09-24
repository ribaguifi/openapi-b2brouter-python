# GetTaxReportSettings200ResponseTaxReportSettingsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | The Tax Report Authority code. | [optional] 
**start_date** | **datetime** | Date when the Tax Report Setting was enabled | [optional] 
**auto_generate** | **bool** | Generate the Tax Report automatically | [optional] [default to True]
**auto_send** | **bool** | Send the Tax Report automatically | [optional] [default to True]
**enabled** | **bool** | Represents if the tax report setting is enabled | [optional] [default to True]
**delegation** | **str** | Tax Authority Delegation. | [optional] 
**reason_vat_exempt** | **str** | TicketBAI Reason for VAT Exempt. | [optional] 
**special_regime_key** | **str** | TicketBAI Special Regime Key. | [optional] 
**reason_no_subject** | **str** | Default TicketBAI Reason for No Subject. | [optional] 
**credit_note_code** | **str** | Default TicketBAI Credit Note Code. | [optional] 
**type_operation** | **str** | Default TicketBAI Type of Operation. | [optional] 
**epigraph** | **str** | TicketBAI Epigraph needed for bizkaia delegation. | [optional] 
**locked** | **bool** | Cannot be completely modified or deleted | [optional] [readonly] 
**created_at** | **datetime** | Date when the Tax Report Setting was created | [optional] [readonly] 
**updated_at** | **datetime** | Date when the Tax Report Setting was last updated | [optional] [readonly] 

## Example

```python
from openapi_client.models.get_tax_report_settings200_response_tax_report_settings_inner import GetTaxReportSettings200ResponseTaxReportSettingsInner

# TODO update the JSON string below
json = "{}"
# create an instance of GetTaxReportSettings200ResponseTaxReportSettingsInner from a JSON string
get_tax_report_settings200_response_tax_report_settings_inner_instance = GetTaxReportSettings200ResponseTaxReportSettingsInner.from_json(json)
# print the JSON string representation of the object
print(GetTaxReportSettings200ResponseTaxReportSettingsInner.to_json())

# convert the object into a dict
get_tax_report_settings200_response_tax_report_settings_inner_dict = get_tax_report_settings200_response_tax_report_settings_inner_instance.to_dict()
# create an instance of GetTaxReportSettings200ResponseTaxReportSettingsInner from a dict
get_tax_report_settings200_response_tax_report_settings_inner_from_dict = GetTaxReportSettings200ResponseTaxReportSettingsInner.from_dict(get_tax_report_settings200_response_tax_report_settings_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


