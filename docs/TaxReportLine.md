# TaxReportLine

A group of business terms providing information on individual Tax Report lines. This is only used when creating TicketBAI Tax Reports.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | A unique identifier for this TaxReportLine across all the system. | [optional] [readonly] 
**quantity** | **float** | Invoiced quantity. | 
**price** | **float** | The price of an item, exclusive of VAT. | 
**description** | **str** | Item Name. | 
**discount_amount** | **float** | Discount amount. | [optional] 
**charge_amount** | **float** | Charge amount. | [optional] 
**tax_inclusive_amount** | **float** | The total amount of the line including taxes. | 
**tax_exclusive_amount** | **float** | The total amount of the line excluding taxes. | [optional] 
**tax_amount** | **float** | The total tax amount of the line. | [optional] 

## Example

```python
from openapi_client.models.tax_report_line import TaxReportLine

# TODO update the JSON string below
json = "{}"
# create an instance of TaxReportLine from a JSON string
tax_report_line_instance = TaxReportLine.from_json(json)
# print the JSON string representation of the object
print(TaxReportLine.to_json())

# convert the object into a dict
tax_report_line_dict = tax_report_line_instance.to_dict()
# create an instance of TaxReportLine from a dict
tax_report_line_from_dict = TaxReportLine.from_dict(tax_report_line_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


