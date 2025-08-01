# Geo

Geo Endpoints

```python
geo_controller = client.geo
```

## Class Name

`GeoController`

## Methods

* [Find Admin Divisions Using GET](../../doc/controllers/geo.md#find-admin-divisions-using-get)
* [Get Admin Division Using GET](../../doc/controllers/geo.md#get-admin-division-using-get)
* [Find Cities Near Admin Division Using GET](../../doc/controllers/geo.md#find-cities-near-admin-division-using-get)
* [Find Divisions Near Admin Division Using GET](../../doc/controllers/geo.md#find-divisions-near-admin-division-using-get)
* [Find Cities Using GET](../../doc/controllers/geo.md#find-cities-using-get)
* [Get City Using GET](../../doc/controllers/geo.md#get-city-using-get)
* [Get City Date Time Using GET](../../doc/controllers/geo.md#get-city-date-time-using-get)
* [Get City Distance Using GET](../../doc/controllers/geo.md#get-city-distance-using-get)
* [Get City Located in Using GET](../../doc/controllers/geo.md#get-city-located-in-using-get)
* [Find Cities Near City Using GET](../../doc/controllers/geo.md#find-cities-near-city-using-get)
* [Get City Time Using GET](../../doc/controllers/geo.md#get-city-time-using-get)
* [Get Countries Using GET](../../doc/controllers/geo.md#get-countries-using-get)
* [Get Country Using GET](../../doc/controllers/geo.md#get-country-using-get)
* [Get Regions Using GET](../../doc/controllers/geo.md#get-regions-using-get)
* [Get Region Using GET](../../doc/controllers/geo.md#get-region-using-get)
* [Find Region Divisions Using GET](../../doc/controllers/geo.md#find-region-divisions-using-get)
* [Find Region Cities Using GET](../../doc/controllers/geo.md#find-region-cities-using-get)
* [Find Cities Near Location Using GET](../../doc/controllers/geo.md#find-cities-near-location-using-get)
* [Find Divisions Near Location Using GET](../../doc/controllers/geo.md#find-divisions-near-location-using-get)


# Find Admin Divisions Using GET

Find administrative divisions, filtering by optional criteria. If no criteria are set, you will get back all
known divisions.

```python
def find_admin_divisions_using_get(self,
                                  location=None,
                                  radius=None,
                                  distance_unit='MI',
                                  country_ids=None,
                                  excluded_country_ids=None,
                                  min_population=None,
                                  max_population=None,
                                  name_prefix=None,
                                  name_prefix_default_lang_results=True,
                                  time_zone_ids=None,
                                  ascii_mode=False,
                                  hateoas_mode=True,
                                  language_code=None,
                                  limit=10,
                                  offset=0,
                                  sort=None,
                                  include_deleted='NONE')
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `location` | `str` | Query, Optional | Only places near this location. Latitude/longitude in ISO-6709 format: ±DD.DDDD±DDD.DDDD |
| `radius` | `int` | Query, Optional | The location radius within which to find places |
| `distance_unit` | `str` | Query, Optional | The unit of distance: MI \| KM<br><br>**Default**: `'MI'` |
| `country_ids` | `str` | Query, Optional | Only places in these countries (comma-delimited country codes or WikiData ids) |
| `excluded_country_ids` | `str` | Query, Optional | Only places NOT in these countries (comma-delimited country codes or WikiData ids) |
| `min_population` | `int` | Query, Optional | Only places having at least this population |
| `max_population` | `int` | Query, Optional | Only places having no more than this population |
| `name_prefix` | `str` | Query, Optional | Only entities whose names start with this prefix. If languageCode is set, the prefix will be matched on the name<br>as it appears in that language. |
| `name_prefix_default_lang_results` | `bool` | Query, Optional | When name-prefix matching, whether or not to match on names in the default language if a non-default languageCode is set.<br><br>**Default**: `True` |
| `time_zone_ids` | `str` | Query, Optional | Only places in these time-zones (comma-delimited) |
| `ascii_mode` | `bool` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `False` |
| `hateoas_mode` | `bool` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `True` |
| `language_code` | `str` | Query, Optional | Display results in this language |
| `limit` | `int` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `int` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `sort` | `str` | Query, Optional | How to sort places.<br>Format: ±SORT_FIELD,±SORT_FIELD<br>where SORT_FIELD = countryCode \| elevation \| name \| population |
| `include_deleted` | `str` | Query, Optional | Whether to include any divisions marked deleted: ALL \| SINCE_YESTERDAY \| SINCE_LAST_WEEK \| NONE<br><br>**Default**: `'NONE'` |

## Response Type

[`PopulatedPlacesResponse`](../../doc/models/populated-places-response.md)

## Example Usage

```python
distance_unit = 'MI'

name_prefix_default_lang_results = True

ascii_mode = False

hateoas_mode = True

limit = 10

offset = 0

include_deleted = 'NONE'

result = geo_controller.find_admin_divisions_using_get(
    distance_unit=distance_unit,
    name_prefix_default_lang_results=name_prefix_default_lang_results,
    ascii_mode=ascii_mode,
    hateoas_mode=hateoas_mode,
    limit=limit,
    offset=offset,
    include_deleted=include_deleted
)
print(result)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `APIException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Get Admin Division Using GET

Get the details for a specific administrative division, including location coordinates, population, and
elevation above sea-level (if available).

```python
def get_admin_division_using_get(self,
                                division_id,
                                ascii_mode=False,
                                language_code=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `division_id` | `str` | Template, Required | An admin-division id (either native 'id' or 'wikiDataId') |
| `ascii_mode` | `bool` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `False` |
| `language_code` | `str` | Query, Optional | Display results in this language |

## Response Type

[`PopulatedPlaceResponse`](../../doc/models/populated-place-response.md)

## Example Usage

```python
division_id = 'divisionId2'

ascii_mode = False

result = geo_controller.get_admin_division_using_get(
    division_id,
    ascii_mode=ascii_mode
)
print(result)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `APIException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 404 | 404 - Not Found | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Find Cities Near Admin Division Using GET

Find cities near the given administrative division, filtering by optional criteria. If no criteria are set, you
will get back all known cities.

```python
def find_cities_near_admin_division_using_get(self,
                                             division_id,
                                             radius=None,
                                             distance_unit='MI',
                                             country_ids=None,
                                             excluded_country_ids=None,
                                             min_population=None,
                                             max_population=None,
                                             name_prefix=None,
                                             name_prefix_default_lang_results=True,
                                             time_zone_ids=None,
                                             types=None,
                                             ascii_mode=False,
                                             hateoas_mode=True,
                                             language_code=None,
                                             limit=10,
                                             offset=0,
                                             sort=None,
                                             include_deleted='NONE')
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `division_id` | `str` | Template, Required | An admin-division id (either native 'id' or 'wikiDataId') |
| `radius` | `int` | Query, Optional | The location radius within which to find places |
| `distance_unit` | `str` | Query, Optional | The unit of distance: MI \| KM<br><br>**Default**: `'MI'` |
| `country_ids` | `str` | Query, Optional | Only places in these countries (comma-delimited country codes or WikiData ids) |
| `excluded_country_ids` | `str` | Query, Optional | Only places NOT in these countries (comma-delimited country codes or WikiData ids) |
| `min_population` | `int` | Query, Optional | Only places having at least this population |
| `max_population` | `int` | Query, Optional | Only places having no more than this population |
| `name_prefix` | `str` | Query, Optional | Only entities whose names start with this prefix. If languageCode is set, the prefix will be matched on the name<br>as it appears in that language. |
| `name_prefix_default_lang_results` | `bool` | Query, Optional | When name-prefix matching, whether or not to match on names in the default language if a non-default languageCode is set.<br><br>**Default**: `True` |
| `time_zone_ids` | `str` | Query, Optional | Only places in these time-zones (comma-delimited) |
| `types` | `str` | Query, Optional | Only places for these types (comma-delimited): CITY \| ADM2 |
| `ascii_mode` | `bool` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `False` |
| `hateoas_mode` | `bool` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `True` |
| `language_code` | `str` | Query, Optional | Display results in this language |
| `limit` | `int` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `int` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `sort` | `str` | Query, Optional | How to sort places.<br>Format: ±SORT_FIELD,±SORT_FIELD<br>where SORT_FIELD = countryCode \| elevation \| name \| population |
| `include_deleted` | `str` | Query, Optional | Whether to include any divisions marked deleted: ALL \| SINCE_YESTERDAY \| SINCE_LAST_WEEK \| NONE<br><br>**Default**: `'NONE'` |

## Response Type

[`PopulatedPlacesResponse`](../../doc/models/populated-places-response.md)

## Example Usage

```python
division_id = 'divisionId2'

distance_unit = 'MI'

name_prefix_default_lang_results = True

ascii_mode = False

hateoas_mode = True

limit = 10

offset = 0

include_deleted = 'NONE'

result = geo_controller.find_cities_near_admin_division_using_get(
    division_id,
    distance_unit=distance_unit,
    name_prefix_default_lang_results=name_prefix_default_lang_results,
    ascii_mode=ascii_mode,
    hateoas_mode=hateoas_mode,
    limit=limit,
    offset=offset,
    include_deleted=include_deleted
)
print(result)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `APIException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 404 | 404 - Not Found | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Find Divisions Near Admin Division Using GET

Find administrative divisions near the given origin division, filtering by optional criteria. If no criteria
are set, you will get back all known divisions.

```python
def find_divisions_near_admin_division_using_get(self,
                                                division_id,
                                                radius=None,
                                                distance_unit='MI',
                                                country_ids=None,
                                                excluded_country_ids=None,
                                                min_population=None,
                                                max_population=None,
                                                name_prefix=None,
                                                name_prefix_default_lang_results=True,
                                                time_zone_ids=None,
                                                ascii_mode=False,
                                                hateoas_mode=True,
                                                language_code=None,
                                                limit=10,
                                                offset=0,
                                                sort=None,
                                                include_deleted='NONE')
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `division_id` | `str` | Template, Required | An admin-division id (either native 'id' or 'wikiDataId') |
| `radius` | `int` | Query, Optional | The location radius within which to find places |
| `distance_unit` | `str` | Query, Optional | The unit of distance: MI \| KM<br><br>**Default**: `'MI'` |
| `country_ids` | `str` | Query, Optional | Only places in these countries (comma-delimited country codes or WikiData ids) |
| `excluded_country_ids` | `str` | Query, Optional | Only places NOT in these countries (comma-delimited country codes or WikiData ids) |
| `min_population` | `int` | Query, Optional | Only places having at least this population |
| `max_population` | `int` | Query, Optional | Only places having no more than this population |
| `name_prefix` | `str` | Query, Optional | Only entities whose names start with this prefix. If languageCode is set, the prefix will be matched on the name<br>as it appears in that language. |
| `name_prefix_default_lang_results` | `bool` | Query, Optional | When name-prefix matching, whether or not to match on names in the default language if a non-default languageCode is set.<br><br>**Default**: `True` |
| `time_zone_ids` | `str` | Query, Optional | Only places in these time-zones (comma-delimited) |
| `ascii_mode` | `bool` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `False` |
| `hateoas_mode` | `bool` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `True` |
| `language_code` | `str` | Query, Optional | Display results in this language |
| `limit` | `int` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `int` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `sort` | `str` | Query, Optional | How to sort places.<br>Format: ±SORT_FIELD,±SORT_FIELD<br>where SORT_FIELD = countryCode \| elevation \| name \| population |
| `include_deleted` | `str` | Query, Optional | Whether to include any divisions marked deleted: ALL \| SINCE_YESTERDAY \| SINCE_LAST_WEEK \| NONE<br><br>**Default**: `'NONE'` |

## Response Type

[`PopulatedPlacesResponse`](../../doc/models/populated-places-response.md)

## Example Usage

```python
division_id = 'divisionId2'

distance_unit = 'MI'

name_prefix_default_lang_results = True

ascii_mode = False

hateoas_mode = True

limit = 10

offset = 0

include_deleted = 'NONE'

result = geo_controller.find_divisions_near_admin_division_using_get(
    division_id,
    distance_unit=distance_unit,
    name_prefix_default_lang_results=name_prefix_default_lang_results,
    ascii_mode=ascii_mode,
    hateoas_mode=hateoas_mode,
    limit=limit,
    offset=offset,
    include_deleted=include_deleted
)
print(result)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `APIException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 404 | 404 - Not Found | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Find Cities Using GET

Find cities, filtering by optional criteria. If no criteria are set, you will get back all known cities.

```python
def find_cities_using_get(self,
                         location=None,
                         radius=None,
                         distance_unit='MI',
                         country_ids=None,
                         excluded_country_ids=None,
                         min_population=None,
                         max_population=None,
                         name_prefix=None,
                         name_prefix_default_lang_results=True,
                         time_zone_ids=None,
                         types=None,
                         ascii_mode=False,
                         hateoas_mode=True,
                         language_code=None,
                         limit=10,
                         offset=0,
                         sort=None,
                         include_deleted='NONE')
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `location` | `str` | Query, Optional | Only places near this location. Latitude/longitude in ISO-6709 format: ±DD.DDDD±DDD.DDDD |
| `radius` | `int` | Query, Optional | The location radius within which to find places |
| `distance_unit` | `str` | Query, Optional | The unit of distance: MI \| KM<br><br>**Default**: `'MI'` |
| `country_ids` | `str` | Query, Optional | Only places in these countries (comma-delimited country codes or WikiData ids) |
| `excluded_country_ids` | `str` | Query, Optional | Only places NOT in these countries (comma-delimited country codes or WikiData ids) |
| `min_population` | `int` | Query, Optional | Only places having at least this population |
| `max_population` | `int` | Query, Optional | Only places having no more than this population |
| `name_prefix` | `str` | Query, Optional | Only entities whose names start with this prefix. If languageCode is set, the prefix will be matched on the name<br>as it appears in that language. |
| `name_prefix_default_lang_results` | `bool` | Query, Optional | When name-prefix matching, whether or not to match on names in the default language if a non-default languageCode is set.<br><br>**Default**: `True` |
| `time_zone_ids` | `str` | Query, Optional | Only places in these time-zones (comma-delimited) |
| `types` | `str` | Query, Optional | Only places for these types (comma-delimited): CITY \| ADM2 |
| `ascii_mode` | `bool` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `False` |
| `hateoas_mode` | `bool` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `True` |
| `language_code` | `str` | Query, Optional | Display results in this language |
| `limit` | `int` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `int` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `sort` | `str` | Query, Optional | How to sort places.<br>Format: ±SORT_FIELD,±SORT_FIELD<br>where SORT_FIELD = countryCode \| elevation \| name \| population |
| `include_deleted` | `str` | Query, Optional | Whether to include any divisions marked deleted: ALL \| SINCE_YESTERDAY \| SINCE_LAST_WEEK \| NONE<br><br>**Default**: `'NONE'` |

## Response Type

[`PopulatedPlacesResponse`](../../doc/models/populated-places-response.md)

## Example Usage

```python
distance_unit = 'MI'

name_prefix_default_lang_results = True

ascii_mode = False

hateoas_mode = True

limit = 10

offset = 0

include_deleted = 'NONE'

result = geo_controller.find_cities_using_get(
    distance_unit=distance_unit,
    name_prefix_default_lang_results=name_prefix_default_lang_results,
    ascii_mode=ascii_mode,
    hateoas_mode=hateoas_mode,
    limit=limit,
    offset=offset,
    include_deleted=include_deleted
)
print(result)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `APIException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Get City Using GET

Get the details for a specific city, including location coordinates, population, and elevation above sea-level
(if available).

```python
def get_city_using_get(self,
                      city_id,
                      ascii_mode=False,
                      language_code=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `city_id` | `str` | Template, Required | A city id (either native 'id' or 'wikiDataId') |
| `ascii_mode` | `bool` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `False` |
| `language_code` | `str` | Query, Optional | Display results in this language |

## Response Type

[`PopulatedPlaceResponse`](../../doc/models/populated-place-response.md)

## Example Usage

```python
city_id = 'cityId4'

ascii_mode = False

result = geo_controller.get_city_using_get(
    city_id,
    ascii_mode=ascii_mode
)
print(result)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `APIException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 404 | 404 - Not Found | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Get City Date Time Using GET

Get city date-time

```python
def get_city_date_time_using_get(self,
                                city_id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `city_id` | `str` | Template, Required | A city id (either native 'id' or 'wikiDataId') |

## Response Type

[`DateTimeResponse`](../../doc/models/date-time-response.md)

## Example Usage

```python
city_id = 'cityId4'

result = geo_controller.get_city_date_time_using_get(city_id)
print(result)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `APIException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 404 | 404 - Not Found | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Get City Distance Using GET

Get distance from the given city

```python
def get_city_distance_using_get(self,
                               city_id,
                               to_city_id,
                               distance_unit='MI')
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `city_id` | `str` | Template, Required | A city id (either native 'id' or 'wikiDataId') |
| `to_city_id` | `str` | Query, Required | Distance to this city |
| `distance_unit` | `str` | Query, Optional | The unit of distance: MI \| KM<br><br>**Default**: `'MI'` |

## Response Type

[`DistanceResponse`](../../doc/models/distance-response.md)

## Example Usage

```python
city_id = 'cityId4'

to_city_id = 'toCityId8'

distance_unit = 'MI'

result = geo_controller.get_city_distance_using_get(
    city_id,
    to_city_id,
    distance_unit=distance_unit
)
print(result)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `APIException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 404 | 404 - Not Found | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Get City Located in Using GET

Get the details for the containing populated place (e.g., its county or other administrative division), including location coordinates, population, and elevation above sea-level
(if available).

```python
def get_city_located_in_using_get(self,
                                 city_id,
                                 ascii_mode=False,
                                 language_code=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `city_id` | `str` | Template, Required | A city id (either native 'id' or 'wikiDataId') |
| `ascii_mode` | `bool` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `False` |
| `language_code` | `str` | Query, Optional | Display results in this language |

## Response Type

[`PopulatedPlaceResponse`](../../doc/models/populated-place-response.md)

## Example Usage

```python
city_id = 'cityId4'

ascii_mode = False

result = geo_controller.get_city_located_in_using_get(
    city_id,
    ascii_mode=ascii_mode
)
print(result)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `APIException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 404 | 404 - Not Found | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Find Cities Near City Using GET

Find cities near the given origin city, filtering by optional criteria. If no criteria are set, you will get
back all known cities.

```python
def find_cities_near_city_using_get(self,
                                   city_id,
                                   radius=None,
                                   distance_unit='MI',
                                   country_ids=None,
                                   excluded_country_ids=None,
                                   min_population=None,
                                   max_population=None,
                                   name_prefix=None,
                                   name_prefix_default_lang_results=True,
                                   time_zone_ids=None,
                                   types=None,
                                   ascii_mode=False,
                                   hateoas_mode=True,
                                   language_code=None,
                                   limit=10,
                                   offset=0,
                                   sort=None,
                                   include_deleted='NONE')
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `city_id` | `str` | Template, Required | A city id (either native 'id' or 'wikiDataId') |
| `radius` | `int` | Query, Optional | The location radius within which to find places |
| `distance_unit` | `str` | Query, Optional | The unit of distance: MI \| KM<br><br>**Default**: `'MI'` |
| `country_ids` | `str` | Query, Optional | Only places in these countries (comma-delimited country codes or WikiData ids) |
| `excluded_country_ids` | `str` | Query, Optional | Only places NOT in these countries (comma-delimited country codes or WikiData ids) |
| `min_population` | `int` | Query, Optional | Only places having at least this population |
| `max_population` | `int` | Query, Optional | Only places having no more than this population |
| `name_prefix` | `str` | Query, Optional | Only entities whose names start with this prefix. If languageCode is set, the prefix will be matched on the name<br>as it appears in that language. |
| `name_prefix_default_lang_results` | `bool` | Query, Optional | When name-prefix matching, whether or not to match on names in the default language if a non-default languageCode is set.<br><br>**Default**: `True` |
| `time_zone_ids` | `str` | Query, Optional | Only places in these time-zones (comma-delimited) |
| `types` | `str` | Query, Optional | Only places for these types (comma-delimited): CITY \| ADM2 |
| `ascii_mode` | `bool` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `False` |
| `hateoas_mode` | `bool` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `True` |
| `language_code` | `str` | Query, Optional | Display results in this language |
| `limit` | `int` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `int` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `sort` | `str` | Query, Optional | How to sort places.<br>Format: ±SORT_FIELD,±SORT_FIELD<br>where SORT_FIELD = countryCode \| elevation \| name \| population |
| `include_deleted` | `str` | Query, Optional | Whether to include any divisions marked deleted: ALL \| SINCE_YESTERDAY \| SINCE_LAST_WEEK \| NONE<br><br>**Default**: `'NONE'` |

## Response Type

[`PopulatedPlacesResponse`](../../doc/models/populated-places-response.md)

## Example Usage

```python
city_id = 'cityId4'

distance_unit = 'MI'

name_prefix_default_lang_results = True

ascii_mode = False

hateoas_mode = True

limit = 10

offset = 0

include_deleted = 'NONE'

result = geo_controller.find_cities_near_city_using_get(
    city_id,
    distance_unit=distance_unit,
    name_prefix_default_lang_results=name_prefix_default_lang_results,
    ascii_mode=ascii_mode,
    hateoas_mode=hateoas_mode,
    limit=limit,
    offset=offset,
    include_deleted=include_deleted
)
print(result)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `APIException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 404 | 404 - Not Found | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Get City Time Using GET

Get city time

```python
def get_city_time_using_get(self,
                           city_id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `city_id` | `str` | Template, Required | A city id (either native 'id' or 'wikiDataId') |

## Response Type

[`TimeResponse`](../../doc/models/time-response.md)

## Example Usage

```python
city_id = 'cityId4'

result = geo_controller.get_city_time_using_get(city_id)
print(result)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `APIException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 404 | 404 - Not Found | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Get Countries Using GET

Find countries, filtering by optional criteria. If no criteria are set, you will get back all known countries.

```python
def get_countries_using_get(self,
                           currency_code=None,
                           name_prefix=None,
                           name_prefix_default_lang_results=True,
                           ascii_mode=False,
                           hateoas_mode=True,
                           language_code=None,
                           limit=10,
                           offset=0,
                           sort=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `currency_code` | `str` | Query, Optional | Only countries supporting this currency |
| `name_prefix` | `str` | Query, Optional | Only entities whose names start with this prefix. If languageCode is set, the prefix will be matched on the name<br>as it appears in that language. |
| `name_prefix_default_lang_results` | `bool` | Query, Optional | When name-prefix matching, whether or not to match on names in the default language if a non-default languageCode is set.<br><br>**Default**: `True` |
| `ascii_mode` | `bool` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `False` |
| `hateoas_mode` | `bool` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `True` |
| `language_code` | `str` | Query, Optional | Display results in this language |
| `limit` | `int` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `int` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `sort` | `str` | Query, Optional | How to sort countries.<br>Format: ±SORT_FIELD<br>where SORT_FIELD = code \| name |

## Response Type

[`CountriesResponse`](../../doc/models/countries-response.md)

## Example Usage

```python
name_prefix_default_lang_results = True

ascii_mode = False

hateoas_mode = True

limit = 10

offset = 0

result = geo_controller.get_countries_using_get(
    name_prefix_default_lang_results=name_prefix_default_lang_results,
    ascii_mode=ascii_mode,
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


# Get Country Using GET

Get the details for a specific country, including number of regions.

```python
def get_country_using_get(self,
                         country_id,
                         ascii_mode=False,
                         language_code=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `country_id` | `str` | Template, Required | An ISO-3166 country code or WikiData id |
| `ascii_mode` | `bool` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `False` |
| `language_code` | `str` | Query, Optional | Display results in this language |

## Response Type

[`CountryResponse`](../../doc/models/country-response.md)

## Example Usage

```python
country_id = 'countryId6'

ascii_mode = False

result = geo_controller.get_country_using_get(
    country_id,
    ascii_mode=ascii_mode
)
print(result)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `APIException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 404 | 404 - Not Found | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Get Regions Using GET

Get all regions in a specific country. These could be states, provinces, districts, or otherwise major
political divisions.

```python
def get_regions_using_get(self,
                         country_id,
                         name_prefix=None,
                         name_prefix_default_lang_results=True,
                         ascii_mode=False,
                         hateoas_mode=True,
                         language_code=None,
                         limit=10,
                         offset=0,
                         sort=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `country_id` | `str` | Template, Required | An ISO-3166 country code or WikiData id |
| `name_prefix` | `str` | Query, Optional | Only entities whose names start with this prefix. If languageCode is set, the prefix will be matched on the name<br>as it appears in that language. |
| `name_prefix_default_lang_results` | `bool` | Query, Optional | When name-prefix matching, whether or not to match on names in the default language if a non-default languageCode is set.<br><br>**Default**: `True` |
| `ascii_mode` | `bool` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `False` |
| `hateoas_mode` | `bool` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `True` |
| `language_code` | `str` | Query, Optional | Display results in this language |
| `limit` | `int` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `int` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `sort` | `str` | Query, Optional | How to sort regions.<br>Format: ±SORT_FIELD<br>where SORT_FIELD = fipsCode \| isoCode \| name |

## Response Type

[`CountryRegionsResponse`](../../doc/models/country-regions-response.md)

## Example Usage

```python
country_id = 'countryId6'

name_prefix_default_lang_results = True

ascii_mode = False

hateoas_mode = True

limit = 10

offset = 0

result = geo_controller.get_regions_using_get(
    country_id,
    name_prefix_default_lang_results=name_prefix_default_lang_results,
    ascii_mode=ascii_mode,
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
| 404 | 404 - Not Found | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Get Region Using GET

Get the details of a specific country region, including number of cities.

```python
def get_region_using_get(self,
                        country_id,
                        region_code,
                        ascii_mode=False,
                        language_code=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `country_id` | `str` | Template, Required | An ISO-3166 country code or WikiData id |
| `region_code` | `str` | Template, Required | An ISO-3166 or FIPS region code |
| `ascii_mode` | `bool` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `False` |
| `language_code` | `str` | Query, Optional | Display results in this language |

## Response Type

[`CountryRegionResponse`](../../doc/models/country-region-response.md)

## Example Usage

```python
country_id = 'countryId6'

region_code = 'regionCode4'

ascii_mode = False

result = geo_controller.get_region_using_get(
    country_id,
    region_code,
    ascii_mode=ascii_mode
)
print(result)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `APIException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 404 | 404 - Not Found | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Find Region Divisions Using GET

Get the administrative divisions in a specific country region. The country and region info is omitted in the
response.

```python
def find_region_divisions_using_get(self,
                                   country_id,
                                   region_code,
                                   min_population=None,
                                   max_population=None,
                                   name_prefix=None,
                                   name_prefix_default_lang_results=True,
                                   time_zone_ids=None,
                                   ascii_mode=False,
                                   hateoas_mode=True,
                                   language_code=None,
                                   limit=10,
                                   offset=0,
                                   sort=None,
                                   include_deleted='NONE')
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `country_id` | `str` | Template, Required | An ISO-3166 country code or WikiData id |
| `region_code` | `str` | Template, Required | An ISO-3166 or FIPS region code |
| `min_population` | `int` | Query, Optional | Only places having at least this population |
| `max_population` | `int` | Query, Optional | Only places having no more than this population |
| `name_prefix` | `str` | Query, Optional | Only entities whose names start with this prefix. If languageCode is set, the prefix will be matched on the name<br>as it appears in that language. |
| `name_prefix_default_lang_results` | `bool` | Query, Optional | When name-prefix matching, whether or not to match on names in the default language if a non-default languageCode is set.<br><br>**Default**: `True` |
| `time_zone_ids` | `str` | Query, Optional | Only places in these time-zones (comma-delimited) |
| `ascii_mode` | `bool` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `False` |
| `hateoas_mode` | `bool` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `True` |
| `language_code` | `str` | Query, Optional | Display results in this language |
| `limit` | `int` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `int` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `sort` | `str` | Query, Optional | How to sort place results.<br>'Format: ±SORT_FIELD,±SORT_FIELD'<br>where SORT_FIELD = elevation \| name \| population |
| `include_deleted` | `str` | Query, Optional | Whether to include any divisions marked deleted: ALL \| SINCE_YESTERDAY \| SINCE_LAST_WEEK \| NONE<br><br>**Default**: `'NONE'` |

## Response Type

[`PopulatedPlacesResponse`](../../doc/models/populated-places-response.md)

## Example Usage

```python
country_id = 'countryId6'

region_code = 'regionCode4'

name_prefix_default_lang_results = True

ascii_mode = False

hateoas_mode = True

limit = 10

offset = 0

include_deleted = 'NONE'

result = geo_controller.find_region_divisions_using_get(
    country_id,
    region_code,
    name_prefix_default_lang_results=name_prefix_default_lang_results,
    ascii_mode=ascii_mode,
    hateoas_mode=hateoas_mode,
    limit=limit,
    offset=offset,
    include_deleted=include_deleted
)
print(result)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `APIException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 404 | 404 - Not Found | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Find Region Cities Using GET

Get the cities in a specific country region. The country and region info is omitted in the response.

```python
def find_region_cities_using_get(self,
                                country_id,
                                region_code,
                                min_population=None,
                                max_population=None,
                                name_prefix=None,
                                name_prefix_default_lang_results=True,
                                time_zone_ids=None,
                                types=None,
                                ascii_mode=False,
                                hateoas_mode=True,
                                language_code=None,
                                limit=10,
                                offset=0,
                                sort=None,
                                include_deleted='NONE')
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `country_id` | `str` | Template, Required | An ISO-3166 country code or WikiData id |
| `region_code` | `str` | Template, Required | An ISO-3166 or FIPS region code |
| `min_population` | `int` | Query, Optional | Only places having at least this population |
| `max_population` | `int` | Query, Optional | Only places having no more than this population |
| `name_prefix` | `str` | Query, Optional | Only entities whose names start with this prefix. If languageCode is set, the prefix will be matched on the name<br>as it appears in that language. |
| `name_prefix_default_lang_results` | `bool` | Query, Optional | When name-prefix matching, whether or not to match on names in the default language if a non-default languageCode is set.<br><br>**Default**: `True` |
| `time_zone_ids` | `str` | Query, Optional | Only places in these time-zones (comma-delimited) |
| `types` | `str` | Query, Optional | Only places for these types (comma-delimited): CITY \| ADM2 |
| `ascii_mode` | `bool` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `False` |
| `hateoas_mode` | `bool` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `True` |
| `language_code` | `str` | Query, Optional | Display results in this language |
| `limit` | `int` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `int` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `sort` | `str` | Query, Optional | How to sort place results.<br>'Format: ±SORT_FIELD,±SORT_FIELD'<br>where SORT_FIELD = elevation \| name \| population |
| `include_deleted` | `str` | Query, Optional | Whether to include any divisions marked deleted: ALL \| SINCE_YESTERDAY \| SINCE_LAST_WEEK \| NONE<br><br>**Default**: `'NONE'` |

## Response Type

[`PopulatedPlacesResponse`](../../doc/models/populated-places-response.md)

## Example Usage

```python
country_id = 'countryId6'

region_code = 'regionCode4'

name_prefix_default_lang_results = True

ascii_mode = False

hateoas_mode = True

limit = 10

offset = 0

include_deleted = 'NONE'

result = geo_controller.find_region_cities_using_get(
    country_id,
    region_code,
    name_prefix_default_lang_results=name_prefix_default_lang_results,
    ascii_mode=ascii_mode,
    hateoas_mode=hateoas_mode,
    limit=limit,
    offset=offset,
    include_deleted=include_deleted
)
print(result)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `APIException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 404 | 404 - Not Found | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Find Cities Near Location Using GET

Find cities near the given location, filtering by optional criteria. If no criteria are set, you will get back
all known cities.

```python
def find_cities_near_location_using_get(self,
                                       location_id,
                                       radius=None,
                                       distance_unit='MI',
                                       country_ids=None,
                                       excluded_country_ids=None,
                                       min_population=None,
                                       max_population=None,
                                       name_prefix=None,
                                       name_prefix_default_lang_results=True,
                                       time_zone_ids=None,
                                       types=None,
                                       ascii_mode=False,
                                       hateoas_mode=True,
                                       language_code=None,
                                       limit=10,
                                       offset=0,
                                       sort=None,
                                       include_deleted='NONE')
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `location_id` | `str` | Template, Required | A latitude/longitude in ISO-6709 format: ±DD.DDDD±DDD.DDDD |
| `radius` | `int` | Query, Optional | The location radius within which to find places |
| `distance_unit` | `str` | Query, Optional | The unit of distance: MI \| KM<br><br>**Default**: `'MI'` |
| `country_ids` | `str` | Query, Optional | Only places in these countries (comma-delimited country codes or WikiData ids) |
| `excluded_country_ids` | `str` | Query, Optional | Only places NOT in these countries (comma-delimited country codes or WikiData ids) |
| `min_population` | `int` | Query, Optional | Only places having at least this population |
| `max_population` | `int` | Query, Optional | Only places having no more than this population |
| `name_prefix` | `str` | Query, Optional | Only entities whose names start with this prefix. If languageCode is set, the prefix will be matched on the name<br>as it appears in that language. |
| `name_prefix_default_lang_results` | `bool` | Query, Optional | When name-prefix matching, whether or not to match on names in the default language if a non-default languageCode is set.<br><br>**Default**: `True` |
| `time_zone_ids` | `str` | Query, Optional | Only places in these time-zones (comma-delimited) |
| `types` | `str` | Query, Optional | Only places for these types (comma-delimited): CITY \| ADM2 |
| `ascii_mode` | `bool` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `False` |
| `hateoas_mode` | `bool` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `True` |
| `language_code` | `str` | Query, Optional | Display results in this language |
| `limit` | `int` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `int` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `sort` | `str` | Query, Optional | How to sort places.<br>Format: ±SORT_FIELD,±SORT_FIELD<br>where SORT_FIELD = countryCode \| elevation \| name \| population |
| `include_deleted` | `str` | Query, Optional | Whether to include any divisions marked deleted: ALL \| SINCE_YESTERDAY \| SINCE_LAST_WEEK \| NONE<br><br>**Default**: `'NONE'` |

## Response Type

[`PopulatedPlacesResponse`](../../doc/models/populated-places-response.md)

## Example Usage

```python
location_id = 'locationId2'

distance_unit = 'MI'

name_prefix_default_lang_results = True

ascii_mode = False

hateoas_mode = True

limit = 10

offset = 0

include_deleted = 'NONE'

result = geo_controller.find_cities_near_location_using_get(
    location_id,
    distance_unit=distance_unit,
    name_prefix_default_lang_results=name_prefix_default_lang_results,
    ascii_mode=ascii_mode,
    hateoas_mode=hateoas_mode,
    limit=limit,
    offset=offset,
    include_deleted=include_deleted
)
print(result)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `APIException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Find Divisions Near Location Using GET

Find administrative divisions near the given location, filtering by optional criteria. If no criteria are set,
you will get back all known divisions.

```python
def find_divisions_near_location_using_get(self,
                                          location_id,
                                          radius=None,
                                          distance_unit='MI',
                                          country_ids=None,
                                          excluded_country_ids=None,
                                          min_population=None,
                                          max_population=None,
                                          name_prefix=None,
                                          name_prefix_default_lang_results=True,
                                          time_zone_ids=None,
                                          ascii_mode=False,
                                          hateoas_mode=True,
                                          language_code=None,
                                          limit=10,
                                          offset=0,
                                          sort=None,
                                          include_deleted='NONE')
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `location_id` | `str` | Template, Required | A latitude/longitude in ISO-6709 format: ±DD.DDDD±DDD.DDDD |
| `radius` | `int` | Query, Optional | The location radius within which to find places |
| `distance_unit` | `str` | Query, Optional | The unit of distance: MI \| KM<br><br>**Default**: `'MI'` |
| `country_ids` | `str` | Query, Optional | Only places in these countries (comma-delimited country codes or WikiData ids) |
| `excluded_country_ids` | `str` | Query, Optional | Only places NOT in these countries (comma-delimited country codes or WikiData ids) |
| `min_population` | `int` | Query, Optional | Only places having at least this population |
| `max_population` | `int` | Query, Optional | Only places having no more than this population |
| `name_prefix` | `str` | Query, Optional | Only entities whose names start with this prefix. If languageCode is set, the prefix will be matched on the name<br>as it appears in that language. |
| `name_prefix_default_lang_results` | `bool` | Query, Optional | When name-prefix matching, whether or not to match on names in the default language if a non-default languageCode is set.<br><br>**Default**: `True` |
| `time_zone_ids` | `str` | Query, Optional | Only places in these time-zones (comma-delimited) |
| `ascii_mode` | `bool` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `False` |
| `hateoas_mode` | `bool` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `True` |
| `language_code` | `str` | Query, Optional | Display results in this language |
| `limit` | `int` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `int` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `sort` | `str` | Query, Optional | How to sort places.<br>Format: ±SORT_FIELD,±SORT_FIELD<br>where SORT_FIELD = countryCode \| elevation \| name \| population |
| `include_deleted` | `str` | Query, Optional | Whether to include any divisions marked deleted: ALL \| SINCE_YESTERDAY \| SINCE_LAST_WEEK \| NONE<br><br>**Default**: `'NONE'` |

## Response Type

[`PopulatedPlacesResponse`](../../doc/models/populated-places-response.md)

## Example Usage

```python
location_id = 'locationId2'

distance_unit = 'MI'

name_prefix_default_lang_results = True

ascii_mode = False

hateoas_mode = True

limit = 10

offset = 0

include_deleted = 'NONE'

result = geo_controller.find_divisions_near_location_using_get(
    location_id,
    distance_unit=distance_unit,
    name_prefix_default_lang_results=name_prefix_default_lang_results,
    ascii_mode=ascii_mode,
    hateoas_mode=hateoas_mode,
    limit=limit,
    offset=offset,
    include_deleted=include_deleted
)
print(result)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `APIException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |

