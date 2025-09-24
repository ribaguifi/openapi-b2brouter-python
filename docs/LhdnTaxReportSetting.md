# LhdnTaxReportSetting

Represents a tax report settings for 'lhdn' as an object

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | The Tax Report Authority code. | [optional] 
**start_date** | **datetime** | Date when the Tax Report Setting was enabled. If not provided, the current date and time will be used.. | [optional] 
**auto_generate** | **bool** | Generate the Tax Report automatically | [optional] [default to True]
**auto_send** | **bool** | Send the Tax Report automatically | [optional] [default to True]
**enabled** | **bool** | Represents if the tax report setting is enabled | [optional] [default to True]
**msic** | **str** | Malaysia Standard Industrial Classification (MSIC) Code | [optional] 
**type_operation** | **str** | Default Type of Operation. | [optional] 
**classification_code** | **str** | Default classification code, that defines the category of products or services being billed as a result of a commercial transaction.  | [optional] 
**locked** | **bool** | Cannot be completely modified or deleted | [optional] [readonly] 
**created_at** | **datetime** | Date when the Tax Report Setting was created | [optional] [readonly] 
**updated_at** | **datetime** | Date when the Tax Report Setting was updated | [optional] [readonly] 

## Example

```python
from openapi_client.models.lhdn_tax_report_setting import LhdnTaxReportSetting

# TODO update the JSON string below
json = "{}"
# create an instance of LhdnTaxReportSetting from a JSON string
lhdn_tax_report_setting_instance = LhdnTaxReportSetting.from_json(json)
# print the JSON string representation of the object
print(LhdnTaxReportSetting.to_json())

# convert the object into a dict
lhdn_tax_report_setting_dict = lhdn_tax_report_setting_instance.to_dict()
# create an instance of LhdnTaxReportSetting from a dict
lhdn_tax_report_setting_from_dict = LhdnTaxReportSetting.from_dict(lhdn_tax_report_setting_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


