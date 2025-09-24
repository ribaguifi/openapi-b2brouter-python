# CreateTaxReportSettingRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tax_report_setting** | [**CreateTaxReportSettingRequestTaxReportSetting**](CreateTaxReportSettingRequestTaxReportSetting.md) |  | 

## Example

```python
from openapi_client.models.create_tax_report_setting_request import CreateTaxReportSettingRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateTaxReportSettingRequest from a JSON string
create_tax_report_setting_request_instance = CreateTaxReportSettingRequest.from_json(json)
# print the JSON string representation of the object
print(CreateTaxReportSettingRequest.to_json())

# convert the object into a dict
create_tax_report_setting_request_dict = create_tax_report_setting_request_instance.to_dict()
# create an instance of CreateTaxReportSettingRequest from a dict
create_tax_report_setting_request_from_dict = CreateTaxReportSettingRequest.from_dict(create_tax_report_setting_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


