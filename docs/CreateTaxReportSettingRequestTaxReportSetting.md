# CreateTaxReportSettingRequestTaxReportSetting


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | The Tax Report Authority code. | [optional] 
**start_date** | **datetime** | Date when the Tax Report Setting was enabled | [optional] 
**auto_generate** | **bool** | Generate the Tax Report automatically | [optional] [default to True]
**auto_send** | **bool** | Send the Tax Report automatically | [optional] [default to True]
**enabled** | **bool** | Represents if the tax report setting is enabled | [optional] [default to True]
**reason_vat_exempt** | **str** | TicketBAI Reason for VAT Exempt. | [optional] 
**special_regime_key** | **str** | TicketBAI Special Regime Key. | [optional] 
**special_regime_key_igic** | **str** | VeriFactu Special Regime Key for IGIC tax. | [optional] 
**reason_no_subject** | **str** | Default TicketBAI Reason for No Subject. | [optional] 
**credit_note_code** | **str** | Default TicketBAI Credit Note Code. | [optional] 
**locked** | **bool** | Cannot be completely modified or deleted | [optional] [readonly] 
**created_at** | **datetime** | Date when the Tax Report Setting was created | [optional] [readonly] 
**updated_at** | **datetime** | Date when the Tax Report Setting was last updated | [optional] [readonly] 
**delegation** | **str** | Tax Authority Delegation. | [optional] 
**type_operation** | **str** | Default TicketBAI Type of Operation. | [optional] 
**epigraph** | **str** | TicketBAI Epigraph needed for bizkaia delegation. | [optional] 

## Example

```python
from openapi_client.models.create_tax_report_setting_request_tax_report_setting import CreateTaxReportSettingRequestTaxReportSetting

# TODO update the JSON string below
json = "{}"
# create an instance of CreateTaxReportSettingRequestTaxReportSetting from a JSON string
create_tax_report_setting_request_tax_report_setting_instance = CreateTaxReportSettingRequestTaxReportSetting.from_json(json)
# print the JSON string representation of the object
print(CreateTaxReportSettingRequestTaxReportSetting.to_json())

# convert the object into a dict
create_tax_report_setting_request_tax_report_setting_dict = create_tax_report_setting_request_tax_report_setting_instance.to_dict()
# create an instance of CreateTaxReportSettingRequestTaxReportSetting from a dict
create_tax_report_setting_request_tax_report_setting_from_dict = CreateTaxReportSettingRequestTaxReportSetting.from_dict(create_tax_report_setting_request_tax_report_setting_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


