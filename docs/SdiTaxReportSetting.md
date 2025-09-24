# SdiTaxReportSetting

Represents a tax report settings for 'sdi' as an object

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | The Tax Report Authority code. | [optional] 
**start_date** | **datetime** | Date when the Tax Report Setting was enabled | [optional] 
**auto_generate** | **bool** | Generate the Tax Report automatically | [optional] [default to True]
**auto_send** | **bool** | Send the Tax Report automatically | [optional] [default to True]
**enabled** | **bool** | Represents if the tax report setting is enabled | [optional] [default to True]
**locked** | **bool** | Cannot be completely modified or deleted | [optional] [readonly] 
**created_at** | **datetime** | Date when the Tax Report Setting was created | [optional] [readonly] 
**updated_at** | **datetime** | Date when the Tax Report Setting was last updated | [optional] [readonly] 

## Example

```python
from openapi_client.models.sdi_tax_report_setting import SdiTaxReportSetting

# TODO update the JSON string below
json = "{}"
# create an instance of SdiTaxReportSetting from a JSON string
sdi_tax_report_setting_instance = SdiTaxReportSetting.from_json(json)
# print the JSON string representation of the object
print(SdiTaxReportSetting.to_json())

# convert the object into a dict
sdi_tax_report_setting_dict = sdi_tax_report_setting_instance.to_dict()
# create an instance of SdiTaxReportSetting from a dict
sdi_tax_report_setting_from_dict = SdiTaxReportSetting.from_dict(sdi_tax_report_setting_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


