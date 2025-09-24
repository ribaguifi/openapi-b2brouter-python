# Tax

Represents a tax as an object

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Tax Name | [optional] 
**base** | **float** | The base amount that may be used to calculate the Tax Amount | [optional] [readonly] 
**amount** | **float** | The amount of the tax. | [optional] [readonly] 
**category** | **str** | Taxes categories  * &#x60;E&#x60; - Exempt  * &#x60;NS&#x60; - NotSubject  * &#x60;Z&#x60; - ZeroRated  * &#x60;S&#x60; - Standard  * &#x60;H&#x60; - High Rate  * &#x60;AA&#x60; - Low Rate  * &#x60;AAA&#x60; - Super Low Rate  * &#x60;AE&#x60; - Reverse  * &#x60;G&#x60; - Free export item, VAT not charged  * &#x60;O&#x60; - Services outside scope of tax  * &#x60;K&#x60; - VAT exempt for EEA intra-community supply of goods and services  | [optional] 
**percent** | **float** | Tax % | [optional] 
**comment** | **str** | Tax comment | [optional] 

## Example

```python
from openapi_client.models.tax import Tax

# TODO update the JSON string below
json = "{}"
# create an instance of Tax from a JSON string
tax_instance = Tax.from_json(json)
# print the JSON string representation of the object
print(Tax.to_json())

# convert the object into a dict
tax_dict = tax_instance.to_dict()
# create an instance of Tax from a dict
tax_from_dict = Tax.from_dict(tax_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


