# VerifactuTaxReportSetting

Represents a tax report settings for VeriFactu as an object

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | The Tax Report Authority code. | [optional] 
**start_date** | **datetime** | Date when the Tax Report Setting was enabled. If not provided, the current date and time will be used. | [optional] 
**auto_generate** | **bool** | Generate the Tax Report automatically | [optional] [default to True]
**auto_send** | **bool** | Send the Tax Report automatically | [optional] [default to True]
**enabled** | **bool** | Represents if the tax report setting is enabled | [optional] [default to True]
**reason_vat_exempt** | **str** | VeriFactu reason code for VAT Exemption.  [VeriFactu codes](https://developer.b2brouter.net/docs/verifactu#exemption-codes).  | [optional] 
**special_regime_key** | **str** | VeriFactu Special Regime Key. [VeriFactu codes](https://developer.b2brouter.net/docs/verifactu#special-regime-key-codes).  | [optional] 
**special_regime_key_igic** | **str** | VeriFactu Special Regime Key for IGIC tax. | [optional] 
**reason_no_subject** | **str** | VeriFactu Reason for No Subject. [VeriFactu codes](https://developer.b2brouter.net/docs/verifactu#non-subject-codes)  | [optional] 
**credit_note_code** | **str** | VeriFactu Credit Note Code. [VeriFactu codes](https://developer.b2brouter.net/docs/verifactu#invoice-type-codes)  | [optional] 
**locked** | **bool** | Cannot be completely modified or deleted | [optional] [readonly] 
**created_at** | **datetime** | Date when the Tax Report Setting was created | [optional] [readonly] 
**updated_at** | **datetime** | Date when the Tax Report Setting was updated | [optional] [readonly] 

## Example

```python
from openapi_client.models.verifactu_tax_report_setting import VerifactuTaxReportSetting

# TODO update the JSON string below
json = "{}"
# create an instance of VerifactuTaxReportSetting from a JSON string
verifactu_tax_report_setting_instance = VerifactuTaxReportSetting.from_json(json)
# print the JSON string representation of the object
print(VerifactuTaxReportSetting.to_json())

# convert the object into a dict
verifactu_tax_report_setting_dict = verifactu_tax_report_setting_instance.to_dict()
# create an instance of VerifactuTaxReportSetting from a dict
verifactu_tax_report_setting_from_dict = VerifactuTaxReportSetting.from_dict(verifactu_tax_report_setting_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


