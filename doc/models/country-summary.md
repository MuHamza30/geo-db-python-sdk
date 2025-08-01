
# Country Summary

Minimal country info

## Structure

`CountrySummary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `str` | Optional | The ISO-3166 country code |
| `currency_codes` | `List[str]` | Optional | A list of supported ISO-4217 currency codes |
| `name` | `str` | Optional | The country name (varies by languageCode) |
| `wiki_data_id` | `str` | Optional | The country WikiData id |

## Example (as JSON)

```json
{
  "code": "US",
  "currencyCodes": [
    "USD"
  ],
  "name": "United States",
  "wikiDataId": "Q30"
}
```

