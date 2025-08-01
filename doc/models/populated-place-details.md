
# Populated Place Details

Full populated-place details

## Structure

`PopulatedPlaceDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `country` | `str` | Optional | The country name (varies by languageCode) |
| `country_code` | `str` | Optional | The ISO-3166 country code |
| `deleted` | `bool` | Optional | If this place has been soft-deleted |
| `elevation_meters` | `int` | Optional | The place elevation (meters) above sea level |
| `id` | `int` | Optional | The place GeoDB native id |
| `latitude` | `float` | Optional | The place latittude (-90.0 to 90.0) |
| `longitude` | `float` | Optional | The place longitude (-180.0 to 180.0) |
| `name` | `str` | Optional | The place name (varies by languageCode) |
| `population` | `int` | Optional | The place population |
| `region` | `str` | Optional | The region name (varies by languageCode) |
| `region_code` | `str` | Optional | The ISO or FIPS region code |
| `timezone` | `str` | Optional | The place timezone id |
| `mtype` | [`PopulatedPlaceTypeEnum`](../../doc/models/populated-place-type-enum.md) | Optional | One of a set of enumerated populated-place types known by the service (currently only level-2 admin divisions and<br>cities) |
| `wiki_data_id` | `str` | Optional | The place WikiData id |

## Example (as JSON)

```json
{
  "country": "United States of America",
  "countryCode": "US",
  "deleted": false,
  "elevationMeters": 10,
  "id": 123214,
  "latitude": 40.67,
  "longitude": -73.94,
  "name": "New York City",
  "population": 8398748,
  "region": "New York",
  "regionCode": "NY",
  "timezone": "America__New_York",
  "type": "CITY",
  "wikiDataId": "Q60"
}
```

