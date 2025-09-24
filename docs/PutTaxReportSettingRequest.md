# PutTaxReportSettingRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tax_report_setting** | [**GetTaxReportSetting200ResponseTaxReportSetting**](GetTaxReportSetting200ResponseTaxReportSetting.md) |  | 

## Example

```python
from openapi_client.models.put_tax_report_setting_request import PutTaxReportSettingRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PutTaxReportSettingRequest from a JSON string
put_tax_report_setting_request_instance = PutTaxReportSettingRequest.from_json(json)
# print the JSON string representation of the object
print(PutTaxReportSettingRequest.to_json())

# convert the object into a dict
put_tax_report_setting_request_dict = put_tax_report_setting_request_instance.to_dict()
# create an instance of PutTaxReportSettingRequest from a dict
put_tax_report_setting_request_from_dict = PutTaxReportSettingRequest.from_dict(put_tax_report_setting_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


