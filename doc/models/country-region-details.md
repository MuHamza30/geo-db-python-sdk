
# Country Region Details

Full country region details

## Structure

`CountryRegionDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `capital` | `str` | Optional | The region's capital city (varies by languageCode) |
| `country_code` | `str` | Optional | An ISO-3166 country code |
| `fips_code` | `str` | Optional | The FIPS 10-4 region code |
| `iso_code` | `str` | Optional | The ISO region code |
| `name` | `str` | Optional | The region name (varies by languageCode) |
| `num_cities` | `int` | Optional | The number of cities in this region |
| `wiki_data_id` | `str` | Optional | The region WikiData id |

## Example (as JSON)

```json
{
  "capital": "Sacramento",
  "countryCode": "US",
  "fipsCode": "6",
  "isoCode": "CA",
  "name": "California",
  "numCities": 1532,
  "wikiDataId": "Q99"
}
```

