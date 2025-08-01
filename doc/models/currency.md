
# Currency

Currency info

## Structure

`Currency`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `str` | Optional | The ISO-4217 currency code |
| `country_codes` | `List[str]` | Optional | A list of ISO-3166 country codes of countries supporting this currency |
| `symbol` | `str` | Optional | The currency symbol |

## Example (as JSON)

```json
{
  "code": "USD",
  "countryCodes": [
    "PR",
    "MP",
    "IO",
    "FM",
    "PW",
    "GU",
    "BQ",
    "TC",
    "VG",
    "AS",
    "VI",
    "TL",
    "UM",
    "MH",
    "EC",
    "US"
  ],
  "symbol": "$"
}
```

