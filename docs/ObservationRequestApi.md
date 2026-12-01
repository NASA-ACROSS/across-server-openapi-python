# across.sdk.v1.ObservationRequestApi

All URIs are relative to */across/api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**archive_observation_request**](ObservationRequestApi.md#archive_observation_request) | **DELETE** /observation-request/{observation_request_id} | Archive an observation request
[**create_observation_request**](ObservationRequestApi.md#create_observation_request) | **POST** /observation-request | Create an observation request
[**create_observation_requests_bulk**](ObservationRequestApi.md#create_observation_requests_bulk) | **POST** /observation-request/bulk | Create many observation requests
[**get_observation_request**](ObservationRequestApi.md#get_observation_request) | **GET** /observation-request/{observation_request_id} | Read an observation request
[**get_observation_requests**](ObservationRequestApi.md#get_observation_requests) | **GET** /observation-request | Read observation request(s)
[**update_observation_request**](ObservationRequestApi.md#update_observation_request) | **PATCH** /observation-request/{observation_request_id} | Update an observation request


# **archive_observation_request**
> UUID archive_observation_request(observation_request_id, reason=reason)

Archive an observation request

Archive an existing observation request for ACROSS.

### Example

* Bearer Authentication (Authorization):

```python
import across.sdk.v1
from across.sdk.v1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to /across/api/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = across.sdk.v1.Configuration(
    host = "/across/api/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: Authorization
configuration = across.sdk.v1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with across.sdk.v1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = across.sdk.v1.ObservationRequestApi(api_client)
    observation_request_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    reason = 'reason_example' # str |  (optional)

    try:
        # Archive an observation request
        api_response = api_instance.archive_observation_request(observation_request_id, reason=reason)
        print("The response of ObservationRequestApi->archive_observation_request:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ObservationRequestApi->archive_observation_request: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **observation_request_id** | **UUID**|  | 
 **reason** | **str**|  | [optional] 

### Return type

**UUID**

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Observation request archived successfully |  -  |
**404** | Observation request not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_observation_request**
> UUID create_observation_request(observation_request_create)

Create an observation request

Create a new observation request for ACROSS.

### Example

* Bearer Authentication (Authorization):

```python
import across.sdk.v1
from across.sdk.v1.models.observation_request_create import ObservationRequestCreate
from across.sdk.v1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to /across/api/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = across.sdk.v1.Configuration(
    host = "/across/api/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: Authorization
configuration = across.sdk.v1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with across.sdk.v1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = across.sdk.v1.ObservationRequestApi(api_client)
    observation_request_create = across.sdk.v1.ObservationRequestCreate() # ObservationRequestCreate | 

    try:
        # Create an observation request
        api_response = api_instance.create_observation_request(observation_request_create)
        print("The response of ObservationRequestApi->create_observation_request:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ObservationRequestApi->create_observation_request: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **observation_request_create** | [**ObservationRequestCreate**](ObservationRequestCreate.md)|  | 

### Return type

**UUID**

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created observation request id |  -  |
**404** | The observation request does not exist. |  -  |
**409** | Duplicate observation request |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_observation_requests_bulk**
> List[Optional[UUID]] create_observation_requests_bulk(observation_request_create_many)

Create many observation requests

Create new observation requests for ACROSS.

### Example

* Bearer Authentication (Authorization):

```python
import across.sdk.v1
from across.sdk.v1.models.observation_request_create_many import ObservationRequestCreateMany
from across.sdk.v1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to /across/api/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = across.sdk.v1.Configuration(
    host = "/across/api/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: Authorization
configuration = across.sdk.v1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with across.sdk.v1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = across.sdk.v1.ObservationRequestApi(api_client)
    observation_request_create_many = across.sdk.v1.ObservationRequestCreateMany() # ObservationRequestCreateMany | 

    try:
        # Create many observation requests
        api_response = api_instance.create_observation_requests_bulk(observation_request_create_many)
        print("The response of ObservationRequestApi->create_observation_requests_bulk:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ObservationRequestApi->create_observation_requests_bulk: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **observation_request_create_many** | [**ObservationRequestCreateMany**](ObservationRequestCreateMany.md)|  | 

### Return type

**List[Optional[UUID]]**

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created observation request ids |  -  |
**404** | The observation request does not exist. |  -  |
**409** | Duplicate observation request |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_observation_request**
> ObservationRequest get_observation_request(observation_request_id)

Read an observation request

Read an observation request by its ID.

### Example

* Bearer Authentication (Authorization):

```python
import across.sdk.v1
from across.sdk.v1.models.observation_request import ObservationRequest
from across.sdk.v1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to /across/api/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = across.sdk.v1.Configuration(
    host = "/across/api/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: Authorization
configuration = across.sdk.v1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with across.sdk.v1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = across.sdk.v1.ObservationRequestApi(api_client)
    observation_request_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 

    try:
        # Read an observation request
        api_response = api_instance.get_observation_request(observation_request_id)
        print("The response of ObservationRequestApi->get_observation_request:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ObservationRequestApi->get_observation_request: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **observation_request_id** | **UUID**|  | 

### Return type

[**ObservationRequest**](ObservationRequest.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Return an observation request |  -  |
**404** | Observation request not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_observation_requests**
> PageObservationRequest get_observation_requests(page=page, page_limit=page_limit, ids=ids, observatory_names=observatory_names, observatory_ids=observatory_ids, telescope_names=telescope_names, telescope_ids=telescope_ids, instrument_names=instrument_names, instrument_ids=instrument_ids, object_name=object_name, object_cone_search_ra=object_cone_search_ra, object_cone_search_dec=object_cone_search_dec, object_cone_search_radius=object_cone_search_radius, begin_date=begin_date, end_date=end_date, status=status, proposal_name=proposal_name, proposal_code=proposal_code, proposal_ids=proposal_ids, is_too=is_too, parent_id=parent_id, include_versions=include_versions)

Read observation request(s)

Read most recent observation requests based on query params

### Example

* Bearer Authentication (Authorization):

```python
import across.sdk.v1
from across.sdk.v1.models.page_observation_request import PageObservationRequest
from across.sdk.v1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to /across/api/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = across.sdk.v1.Configuration(
    host = "/across/api/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: Authorization
configuration = across.sdk.v1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with across.sdk.v1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = across.sdk.v1.ObservationRequestApi(api_client)
    page = 56 # int | Page number (optional)
    page_limit = 56 # int | Records per page (optional)
    ids = None # List[UUID] |  (optional)
    observatory_names = ['observatory_names_example'] # List[Optional[str]] |  (optional)
    observatory_ids = None # List[UUID] |  (optional)
    telescope_names = ['telescope_names_example'] # List[str] |  (optional)
    telescope_ids = None # List[UUID] |  (optional)
    instrument_names = ['instrument_names_example'] # List[str] |  (optional)
    instrument_ids = None # List[UUID] |  (optional)
    object_name = 'object_name_example' # str |  (optional)
    object_cone_search_ra = 3.4 # float |  (optional)
    object_cone_search_dec = 3.4 # float |  (optional)
    object_cone_search_radius = 3.4 # float |  (optional)
    begin_date = '2013-10-20T19:20:30+01:00' # datetime |  (optional)
    end_date = '2013-10-20T19:20:30+01:00' # datetime |  (optional)
    status = across.sdk.v1.ObservationRequestStatus() # ObservationRequestStatus |  (optional)
    proposal_name = 'proposal_name_example' # str |  (optional)
    proposal_code = 'proposal_code_example' # str |  (optional)
    proposal_ids = ['proposal_ids_example'] # List[str] |  (optional)
    is_too = True # bool |  (optional) (default to True)
    parent_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID |  (optional)
    include_versions = False # bool |  (optional) (default to False)

    try:
        # Read observation request(s)
        api_response = api_instance.get_observation_requests(page=page, page_limit=page_limit, ids=ids, observatory_names=observatory_names, observatory_ids=observatory_ids, telescope_names=telescope_names, telescope_ids=telescope_ids, instrument_names=instrument_names, instrument_ids=instrument_ids, object_name=object_name, object_cone_search_ra=object_cone_search_ra, object_cone_search_dec=object_cone_search_dec, object_cone_search_radius=object_cone_search_radius, begin_date=begin_date, end_date=end_date, status=status, proposal_name=proposal_name, proposal_code=proposal_code, proposal_ids=proposal_ids, is_too=is_too, parent_id=parent_id, include_versions=include_versions)
        print("The response of ObservationRequestApi->get_observation_requests:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ObservationRequestApi->get_observation_requests: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**| Page number | [optional] 
 **page_limit** | **int**| Records per page | [optional] 
 **ids** | [**List[UUID]**](UUID.md)|  | [optional] 
 **observatory_names** | [**List[Optional[str]]**](str.md)|  | [optional] 
 **observatory_ids** | [**List[UUID]**](UUID.md)|  | [optional] 
 **telescope_names** | [**List[str]**](str.md)|  | [optional] 
 **telescope_ids** | [**List[UUID]**](UUID.md)|  | [optional] 
 **instrument_names** | [**List[str]**](str.md)|  | [optional] 
 **instrument_ids** | [**List[UUID]**](UUID.md)|  | [optional] 
 **object_name** | **str**|  | [optional] 
 **object_cone_search_ra** | **float**|  | [optional] 
 **object_cone_search_dec** | **float**|  | [optional] 
 **object_cone_search_radius** | **float**|  | [optional] 
 **begin_date** | **datetime**|  | [optional] 
 **end_date** | **datetime**|  | [optional] 
 **status** | [**ObservationRequestStatus**](.md)|  | [optional] 
 **proposal_name** | **str**|  | [optional] 
 **proposal_code** | **str**|  | [optional] 
 **proposal_ids** | [**List[str]**](str.md)|  | [optional] 
 **is_too** | **bool**|  | [optional] [default to True]
 **parent_id** | **UUID**|  | [optional] 
 **include_versions** | **bool**|  | [optional] [default to False]

### Return type

[**PageObservationRequest**](PageObservationRequest.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Return observation requests |  -  |
**404** | The observation request does not exist. |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_observation_request**
> UUID update_observation_request(observation_request_id, observation_request_update)

Update an observation request

Update an existing observation request for ACROSS. Partial updates are acceptable.

### Example

* Bearer Authentication (Authorization):

```python
import across.sdk.v1
from across.sdk.v1.models.observation_request_update import ObservationRequestUpdate
from across.sdk.v1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to /across/api/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = across.sdk.v1.Configuration(
    host = "/across/api/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: Authorization
configuration = across.sdk.v1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with across.sdk.v1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = across.sdk.v1.ObservationRequestApi(api_client)
    observation_request_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    observation_request_update = across.sdk.v1.ObservationRequestUpdate() # ObservationRequestUpdate | 

    try:
        # Update an observation request
        api_response = api_instance.update_observation_request(observation_request_id, observation_request_update)
        print("The response of ObservationRequestApi->update_observation_request:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ObservationRequestApi->update_observation_request: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **observation_request_id** | **UUID**|  | 
 **observation_request_update** | [**ObservationRequestUpdate**](ObservationRequestUpdate.md)|  | 

### Return type

**UUID**

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Updated observation request id |  -  |
**404** | Observation request not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

