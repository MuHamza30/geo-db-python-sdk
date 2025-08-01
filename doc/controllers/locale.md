# Locale

Locale Endpoints

```python
locale_controller = client.locale
```

## Class Name

`LocaleController`

## Methods

* [Get Currencies Using GET](../../doc/controllers/locale.md#get-currencies-using-get)
* [Get Languages Using GET](../../doc/controllers/locale.md#get-languages-using-get)
* [Get Locales Using GET](../../doc/controllers/locale.md#get-locales-using-get)
* [Get Timezones Using GET](../../doc/controllers/locale.md#get-timezones-using-get)
* [Get Time Zone Using GET](../../doc/controllers/locale.md#get-time-zone-using-get)
* [Get Time Zone Date Time Using GET](../../doc/controllers/locale.md#get-time-zone-date-time-using-get)
* [Get Time Zone Time Using GET](../../doc/controllers/locale.md#get-time-zone-time-using-get)


# Get Currencies Using GET

Find currencies, filtering by optional criteria. If no criteria are set, you will get back all known currencies.

```python
def get_currencies_using_get(self,
                            country_id,
                            hateoas_mode=True,
                            limit=10,
                            offset=0)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `country_id` | `str` | Query, Required | Currencies for this country id |
| `hateoas_mode` | `bool` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `True` |
| `limit` | `int` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `int` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |

## Response Type

[`CurrenciesResponse`](../../doc/models/currencies-response.md)

## Example Usage

```python
country_id = 'countryId6'

hateoas_mode = True

limit = 10

offset = 0

result = locale_controller.get_currencies_using_get(
    country_id,
    hateoas_mode=hateoas_mode,
    limit=limit,
    offset=offset
)
print(result)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `APIException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Get Languages Using GET

Get all supported languages

```python
def get_languages_using_get(self,
                           hateoas_mode=True,
                           limit=10,
                           offset=0)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `hateoas_mode` | `bool` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `True` |
| `limit` | `int` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `int` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |

## Response Type

[`LanguagesResponse`](../../doc/models/languages-response.md)

## Example Usage

```python
hateoas_mode = True

limit = 10

offset = 0

result = locale_controller.get_languages_using_get(
    hateoas_mode=hateoas_mode,
    limit=limit,
    offset=offset
)
print(result)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `APIException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Get Locales Using GET

Get all known locales

```python
def get_locales_using_get(self,
                         hateoas_mode=True,
                         limit=10,
                         offset=0)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `hateoas_mode` | `bool` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `True` |
| `limit` | `int` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `int` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |

## Response Type

[`LocalesResponse`](../../doc/models/locales-response.md)

## Example Usage

```python
hateoas_mode = True

limit = 10

offset = 0

result = locale_controller.get_locales_using_get(
    hateoas_mode=hateoas_mode,
    limit=limit,
    offset=offset
)
print(result)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `APIException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Get Timezones Using GET

Get all known time-zones

```python
def get_timezones_using_get(self,
                           hateoas_mode=True,
                           limit=10,
                           offset=0)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `hateoas_mode` | `bool` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `True` |
| `limit` | `int` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `int` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |

## Response Type

[`TimeZonesResponse`](../../doc/models/time-zones-response.md)

## Example Usage

```python
hateoas_mode = True

limit = 10

offset = 0

result = locale_controller.get_timezones_using_get(
    hateoas_mode=hateoas_mode,
    limit=limit,
    offset=offset
)
print(result)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `APIException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Get Time Zone Using GET

Get time-zone

```python
def get_time_zone_using_get(self,
                           zone_id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `zone_id` | `str` | Template, Required | A time-zone id |

## Response Type

[`TimeZoneResponse`](../../doc/models/time-zone-response.md)

## Example Usage

```python
zone_id = 'zoneId8'

result = locale_controller.get_time_zone_using_get(zone_id)
print(result)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `APIException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 404 | 404 - Not Found | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Get Time Zone Date Time Using GET

Get time-zone date-time

```python
def get_time_zone_date_time_using_get(self,
                                     zone_id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `zone_id` | `str` | Template, Required | A time-zone id |

## Response Type

[`DateTimeResponse`](../../doc/models/date-time-response.md)

## Example Usage

```python
zone_id = 'zoneId8'

result = locale_controller.get_time_zone_date_time_using_get(zone_id)
print(result)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `APIException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 404 | 404 - Not Found | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Get Time Zone Time Using GET

Get time-zone time

```python
def get_time_zone_time_using_get(self,
                                zone_id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `zone_id` | `str` | Template, Required | A time-zone id |

## Response Type

[`TimeResponse`](../../doc/models/time-response.md)

## Example Usage

```python
zone_id = 'zoneId8'

result = locale_controller.get_time_zone_time_using_get(zone_id)
print(result)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `APIException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 404 | 404 - Not Found | [`BaseResponseException`](../../doc/models/base-response-exception.md) |

