# across.sdk.v1.ToolsApi

All URIs are relative to */across/api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**calculate_joint_windows_tools_visibility_calculator_windows_get**](ToolsApi.md#calculate_joint_windows_tools_visibility_calculator_windows_get) | **GET** /tools/visibility-calculator/windows | Calculated Joint Visibility Windows
[**calculate_joint_windows_tools_visibility_calculator_windows_get_0**](ToolsApi.md#calculate_joint_windows_tools_visibility_calculator_windows_get_0) | **GET** /tools/visibility-calculator/windows | Calculated Joint Visibility Windows
[**calculate_windows_tools_visibility_calculator_windows_instrument_id_get**](ToolsApi.md#calculate_windows_tools_visibility_calculator_windows_instrument_id_get) | **GET** /tools/visibility-calculator/windows/{instrument_id} | Calculated Visibility Windows
[**calculate_windows_tools_visibility_calculator_windows_instrument_id_get_0**](ToolsApi.md#calculate_windows_tools_visibility_calculator_windows_instrument_id_get_0) | **GET** /tools/visibility-calculator/windows/{instrument_id} | Calculated Visibility Windows
[**resolve_tools_resolve_object_get**](ToolsApi.md#resolve_tools_resolve_object_get) | **GET** /tools/resolve-object | Resolve an object name
[**resolve_tools_resolve_object_get_0**](ToolsApi.md#resolve_tools_resolve_object_get_0) | **GET** /tools/resolve-object | Resolve an object name


# **calculate_joint_windows_tools_visibility_calculator_windows_get**
> JointVisibilityResult calculate_joint_windows_tools_visibility_calculator_windows_get(ra, dec, date_range_begin, date_range_end, instrument_ids, hi_res=hi_res, min_visibility_duration=min_visibility_duration)

Calculated Joint Visibility Windows

Calculate joint visibility windows between instruments for a given observation coordinate 

 Use GET /telescope/ to retrieve a list of telescopes and their associated instruments 

 **NOTICE**: These visibility windows are calculated based on publicly available ephemerides and observatory constraints. As a result, they are rough estimates and will not perfectly reflect the target visibility for each observatory. For detailed visibility windows, we recommend visiting the observatory website or requesting information from the individual science teams. 

 WARNING: This is a long running process and is liable to timeout after a strict 60 second execution limit 

 If you experience issues retrieving results, please scope your date range to be a smaller window or set `hi_res` to `false`

### Example


```python
import across.sdk.v1
from across.sdk.v1.models.joint_visibility_result import JointVisibilityResult
from across.sdk.v1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to /across/api/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = across.sdk.v1.Configuration(
    host = "/across/api/v1"
)


# Enter a context with an instance of the API client
with across.sdk.v1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = across.sdk.v1.ToolsApi(api_client)
    ra = 3.4 # float | 
    dec = 3.4 # float | 
    date_range_begin = '2013-10-20T19:20:30+01:00' # datetime | 
    date_range_end = '2013-10-20T19:20:30+01:00' # datetime | 
    instrument_ids = None # List[Optional[UUID]] | 
    hi_res = True # bool |  (optional) (default to True)
    min_visibility_duration = 0 # int |  (optional) (default to 0)

    try:
        # Calculated Joint Visibility Windows
        api_response = api_instance.calculate_joint_windows_tools_visibility_calculator_windows_get(ra, dec, date_range_begin, date_range_end, instrument_ids, hi_res=hi_res, min_visibility_duration=min_visibility_duration)
        print("The response of ToolsApi->calculate_joint_windows_tools_visibility_calculator_windows_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ToolsApi->calculate_joint_windows_tools_visibility_calculator_windows_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ra** | **float**|  | 
 **dec** | **float**|  | 
 **date_range_begin** | **datetime**|  | 
 **date_range_end** | **datetime**|  | 
 **instrument_ids** | [**List[Optional[UUID]]**](UUID.md)|  | 
 **hi_res** | **bool**|  | [optional] [default to True]
 **min_visibility_duration** | **int**|  | [optional] [default to 0]

### Return type

[**JointVisibilityResult**](JointVisibilityResult.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Return joint visibility window calculation results. |  -  |
**404** | The visibility calculator does not exist. |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **calculate_joint_windows_tools_visibility_calculator_windows_get_0**
> JointVisibilityResult calculate_joint_windows_tools_visibility_calculator_windows_get_0(ra, dec, date_range_begin, date_range_end, instrument_ids, hi_res=hi_res, min_visibility_duration=min_visibility_duration)

Calculated Joint Visibility Windows

Calculate joint visibility windows between instruments for a given observation coordinate 

 Use GET /telescope/ to retrieve a list of telescopes and their associated instruments 

 **NOTICE**: These visibility windows are calculated based on publicly available ephemerides and observatory constraints. As a result, they are rough estimates and will not perfectly reflect the target visibility for each observatory. For detailed visibility windows, we recommend visiting the observatory website or requesting information from the individual science teams. 

 WARNING: This is a long running process and is liable to timeout after a strict 60 second execution limit 

 If you experience issues retrieving results, please scope your date range to be a smaller window or set `hi_res` to `false`

### Example


```python
import across.sdk.v1
from across.sdk.v1.models.joint_visibility_result import JointVisibilityResult
from across.sdk.v1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to /across/api/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = across.sdk.v1.Configuration(
    host = "/across/api/v1"
)


# Enter a context with an instance of the API client
with across.sdk.v1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = across.sdk.v1.ToolsApi(api_client)
    ra = 3.4 # float | 
    dec = 3.4 # float | 
    date_range_begin = '2013-10-20T19:20:30+01:00' # datetime | 
    date_range_end = '2013-10-20T19:20:30+01:00' # datetime | 
    instrument_ids = None # List[Optional[UUID]] | 
    hi_res = True # bool |  (optional) (default to True)
    min_visibility_duration = 0 # int |  (optional) (default to 0)

    try:
        # Calculated Joint Visibility Windows
        api_response = api_instance.calculate_joint_windows_tools_visibility_calculator_windows_get_0(ra, dec, date_range_begin, date_range_end, instrument_ids, hi_res=hi_res, min_visibility_duration=min_visibility_duration)
        print("The response of ToolsApi->calculate_joint_windows_tools_visibility_calculator_windows_get_0:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ToolsApi->calculate_joint_windows_tools_visibility_calculator_windows_get_0: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ra** | **float**|  | 
 **dec** | **float**|  | 
 **date_range_begin** | **datetime**|  | 
 **date_range_end** | **datetime**|  | 
 **instrument_ids** | [**List[Optional[UUID]]**](UUID.md)|  | 
 **hi_res** | **bool**|  | [optional] [default to True]
 **min_visibility_duration** | **int**|  | [optional] [default to 0]

### Return type

[**JointVisibilityResult**](JointVisibilityResult.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Return joint visibility window calculation results. |  -  |
**404** | The visibility calculator does not exist. |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **calculate_windows_tools_visibility_calculator_windows_instrument_id_get**
> VisibilityResult calculate_windows_tools_visibility_calculator_windows_instrument_id_get(instrument_id, ra, dec, date_range_begin, date_range_end, hi_res=hi_res, min_visibility_duration=min_visibility_duration)

Calculated Visibility Windows

Calculate visibility windows of an instrument for a given observation coordinate 

 Use GET /telescope/ to retrieve a list of telescopes and their associated instruments 

 **NOTICE**: These visibility windows are calculated based on publicly available ephemerides and observatory constraints. As a result, they are rough estimates and will not perfectly reflect the target visibility for each observatory. For detailed visibility windows, we recommend visiting the observatory website or requesting information from the individual science teams. 

 WARNING: This is a long running process and is liable to timeout after a strict 60 second execution limit 

 If you experience issues retrieving results, please scope your date range to be a smaller window or set `hi_res` to `false`

### Example


```python
import across.sdk.v1
from across.sdk.v1.models.visibility_result import VisibilityResult
from across.sdk.v1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to /across/api/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = across.sdk.v1.Configuration(
    host = "/across/api/v1"
)


# Enter a context with an instance of the API client
with across.sdk.v1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = across.sdk.v1.ToolsApi(api_client)
    instrument_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    ra = 3.4 # float | 
    dec = 3.4 # float | 
    date_range_begin = '2013-10-20T19:20:30+01:00' # datetime | 
    date_range_end = '2013-10-20T19:20:30+01:00' # datetime | 
    hi_res = True # bool |  (optional) (default to True)
    min_visibility_duration = 0 # int |  (optional) (default to 0)

    try:
        # Calculated Visibility Windows
        api_response = api_instance.calculate_windows_tools_visibility_calculator_windows_instrument_id_get(instrument_id, ra, dec, date_range_begin, date_range_end, hi_res=hi_res, min_visibility_duration=min_visibility_duration)
        print("The response of ToolsApi->calculate_windows_tools_visibility_calculator_windows_instrument_id_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ToolsApi->calculate_windows_tools_visibility_calculator_windows_instrument_id_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **instrument_id** | **UUID**|  | 
 **ra** | **float**|  | 
 **dec** | **float**|  | 
 **date_range_begin** | **datetime**|  | 
 **date_range_end** | **datetime**|  | 
 **hi_res** | **bool**|  | [optional] [default to True]
 **min_visibility_duration** | **int**|  | [optional] [default to 0]

### Return type

[**VisibilityResult**](VisibilityResult.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Return visibility window calculation results. |  -  |
**404** | The visibility calculator does not exist. |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **calculate_windows_tools_visibility_calculator_windows_instrument_id_get_0**
> VisibilityResult calculate_windows_tools_visibility_calculator_windows_instrument_id_get_0(instrument_id, ra, dec, date_range_begin, date_range_end, hi_res=hi_res, min_visibility_duration=min_visibility_duration)

Calculated Visibility Windows

Calculate visibility windows of an instrument for a given observation coordinate 

 Use GET /telescope/ to retrieve a list of telescopes and their associated instruments 

 **NOTICE**: These visibility windows are calculated based on publicly available ephemerides and observatory constraints. As a result, they are rough estimates and will not perfectly reflect the target visibility for each observatory. For detailed visibility windows, we recommend visiting the observatory website or requesting information from the individual science teams. 

 WARNING: This is a long running process and is liable to timeout after a strict 60 second execution limit 

 If you experience issues retrieving results, please scope your date range to be a smaller window or set `hi_res` to `false`

### Example


```python
import across.sdk.v1
from across.sdk.v1.models.visibility_result import VisibilityResult
from across.sdk.v1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to /across/api/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = across.sdk.v1.Configuration(
    host = "/across/api/v1"
)


# Enter a context with an instance of the API client
with across.sdk.v1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = across.sdk.v1.ToolsApi(api_client)
    instrument_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    ra = 3.4 # float | 
    dec = 3.4 # float | 
    date_range_begin = '2013-10-20T19:20:30+01:00' # datetime | 
    date_range_end = '2013-10-20T19:20:30+01:00' # datetime | 
    hi_res = True # bool |  (optional) (default to True)
    min_visibility_duration = 0 # int |  (optional) (default to 0)

    try:
        # Calculated Visibility Windows
        api_response = api_instance.calculate_windows_tools_visibility_calculator_windows_instrument_id_get_0(instrument_id, ra, dec, date_range_begin, date_range_end, hi_res=hi_res, min_visibility_duration=min_visibility_duration)
        print("The response of ToolsApi->calculate_windows_tools_visibility_calculator_windows_instrument_id_get_0:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ToolsApi->calculate_windows_tools_visibility_calculator_windows_instrument_id_get_0: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **instrument_id** | **UUID**|  | 
 **ra** | **float**|  | 
 **dec** | **float**|  | 
 **date_range_begin** | **datetime**|  | 
 **date_range_end** | **datetime**|  | 
 **hi_res** | **bool**|  | [optional] [default to True]
 **min_visibility_duration** | **int**|  | [optional] [default to 0]

### Return type

[**VisibilityResult**](VisibilityResult.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Return visibility window calculation results. |  -  |
**404** | The visibility calculator does not exist. |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **resolve_tools_resolve_object_get**
> NameResolver resolve_tools_resolve_object_get(object_name)

Resolve an object name

Resolve an object name into coordinates

### Example


```python
import across.sdk.v1
from across.sdk.v1.models.name_resolver import NameResolver
from across.sdk.v1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to /across/api/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = across.sdk.v1.Configuration(
    host = "/across/api/v1"
)


# Enter a context with an instance of the API client
with across.sdk.v1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = across.sdk.v1.ToolsApi(api_client)
    object_name = 'object_name_example' # str | 

    try:
        # Resolve an object name
        api_response = api_instance.resolve_tools_resolve_object_get(object_name)
        print("The response of ToolsApi->resolve_tools_resolve_object_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ToolsApi->resolve_tools_resolve_object_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **object_name** | **str**|  | 

### Return type

[**NameResolver**](NameResolver.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Return resolved object coordinates. |  -  |
**404** | The name resolver does not exist. |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **resolve_tools_resolve_object_get_0**
> NameResolver resolve_tools_resolve_object_get_0(object_name)

Resolve an object name

Resolve an object name into coordinates

### Example


```python
import across.sdk.v1
from across.sdk.v1.models.name_resolver import NameResolver
from across.sdk.v1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to /across/api/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = across.sdk.v1.Configuration(
    host = "/across/api/v1"
)


# Enter a context with an instance of the API client
with across.sdk.v1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = across.sdk.v1.ToolsApi(api_client)
    object_name = 'object_name_example' # str | 

    try:
        # Resolve an object name
        api_response = api_instance.resolve_tools_resolve_object_get_0(object_name)
        print("The response of ToolsApi->resolve_tools_resolve_object_get_0:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ToolsApi->resolve_tools_resolve_object_get_0: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **object_name** | **str**|  | 

### Return type

[**NameResolver**](NameResolver.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Return resolved object coordinates. |  -  |
**404** | The name resolver does not exist. |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

