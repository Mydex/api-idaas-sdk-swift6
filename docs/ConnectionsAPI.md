# ConnectionsAPI

All URIs are relative to *https://idp.mydexid.org*

Method | HTTP request | Description
------------- | ------------- | -------------
[**postFtcSetup**](ConnectionsAPI.md#postftcsetup) | **POST** /ftc/setup | Set up a First Time Connection URL.
[**postIdentify**](ConnectionsAPI.md#postidentify) | **POST** /identify | Set up an identification URL.


# **postFtcSetup**
```swift
    open class func postFtcSetup(ftcSetupRequestBody: FtcSetupRequestBody? = nil, completion: @escaping (_ data: FtcUrlResponse?, _ error: Error?) -> Void)
```

Set up a First Time Connection URL.

Generates a one-time URL for a member to complete First Time Connection. Requires OAuth2.0 authentication.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let ftcSetupRequestBody = FtcSetupRequestBody(connectionNid: "connectionNid_example", connectionTokenHash: "connectionTokenHash_example", returnTo: "returnTo_example", mydexid: "mydexid_example", version: 123, linkingToken: "linkingToken_example") // FtcSetupRequestBody |  (optional)

// Set up a First Time Connection URL.
ConnectionsAPI.postFtcSetup(ftcSetupRequestBody: ftcSetupRequestBody) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ftcSetupRequestBody** | [**FtcSetupRequestBody**](FtcSetupRequestBody.md) |  | [optional] 

### Return type

[**FtcUrlResponse**](FtcUrlResponse.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **postIdentify**
```swift
    open class func postIdentify(identifyRequestBody: IdentifyRequestBody? = nil, completion: @escaping (_ data: IdentifyUrlResponse?, _ error: Error?) -> Void)
```

Set up an identification URL.

Generates a one-time URL for identifying a member without requiring them to know their MydexID. Requires OAuth2.0 authentication.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let identifyRequestBody = IdentifyRequestBody(connectionNid: "connectionNid_example", connectionTokenHash: "connectionTokenHash_example", returnTo: "returnTo_example", linkingToken: "linkingToken_example") // IdentifyRequestBody |  (optional)

// Set up an identification URL.
ConnectionsAPI.postIdentify(identifyRequestBody: identifyRequestBody) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **identifyRequestBody** | [**IdentifyRequestBody**](IdentifyRequestBody.md) |  | [optional] 

### Return type

[**IdentifyUrlResponse**](IdentifyUrlResponse.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

