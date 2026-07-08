# ScotAccountAPI

All URIs are relative to *https://idp.mydexid.org*

Method | HTTP request | Description
------------- | ------------- | -------------
[**getMydexIdFromScotAccountSub**](ScotAccountAPI.md#getmydexidfromscotaccountsub) | **GET** /members/scotaccount/{sub} | Check if a ScotAccount sub GUID has an associated MydexID.


# **getMydexIdFromScotAccountSub**
```swift
    open class func getMydexIdFromScotAccountSub(sub: UUID, completion: @escaping (_ data: String?, _ error: Error?) -> Void)
```

Check if a ScotAccount sub GUID has an associated MydexID.

Retrieves the MydexID associated with a ScotAccount GUID.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let sub = 987 // UUID | The ScotAccount GUID

// Check if a ScotAccount sub GUID has an associated MydexID.
ScotAccountAPI.getMydexIdFromScotAccountSub(sub: sub) { (response, error) in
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
 **sub** | **UUID** | The ScotAccount GUID | 

### Return type

**String**

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

