
# Country Region Summary

Minimal country region info

## Structure

`CountryRegionSummary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `country_code` | `str` | Optional | An ISO-3166 country code |
| `fips_code` | `str` | Optional | The FIPS 10-4 region code |
| `iso_code` | `str` | Optional | The ISO region code |
| `name` | `str` | Optional | The region name (varies by languageCode) |
| `wiki_data_id` | `str` | Optional | The region WikiData id |

## Example (as JSON)

```json
{
  "countryCode": "US",
  "fipsCode": "6",
  "isoCode": "CA",
  "name": "California",
  "wikiDataId": "Q99"
}
```

