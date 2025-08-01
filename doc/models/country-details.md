
# Country Details

Full country details

## Structure

`CountryDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `calling_code` | `str` | Optional | The country dialing prefix |
| `code` | `str` | Optional | The ISO-3166 country code |
| `currency_codes` | `List[str]` | Optional | A list of supported ISO-4217 currency codes |
| `flag_image_uri` | `str` | Optional | The country flag image |
| `name` | `str` | Optional | The country name (varies by languageCode) |
| `num_regions` | `int` | Optional | The number of regions in this country |
| `wiki_data_id` | `str` | Optional | The country WikiData id |

## Example (as JSON)

```json
{
  "callingCode": "+1",
  "code": "US",
  "currencyCodes": [
    "USD"
  ],
  "flagImageUri": "http://commons.wikimedia.org/wiki/Special:FilePath/Flag%20of%20the%20United%20States.svg",
  "name": "United States",
  "numRegions": 56,
  "wikiDataId": "Q30"
}
```

