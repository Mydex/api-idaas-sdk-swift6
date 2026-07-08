# MyAccountAPI

All URIs are relative to *https://idp.mydexid.org*

Method | HTTP request | Description
------------- | ------------- | -------------
[**getMydexIdFromMyAccountSvt**](MyAccountAPI.md#getmydexidfrommyaccountsvt) | **GET** /members/myaccount/{svt} | Check if a MyAccount SVT has an associated MydexID.


# **getMydexIdFromMyAccountSvt**
```swift
    open class func getMydexIdFromMyAccountSvt(svt: String, completion: @escaping (_ data: String?, _ error: Error?) -> Void)
```

Check if a MyAccount SVT has an associated MydexID.

Retrieves the MydexID associated with a MyAccount SVT.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let svt = "svt_example" // String | The MyAccount security verification token

// Check if a MyAccount SVT has an associated MydexID.
MyAccountAPI.getMydexIdFromMyAccountSvt(svt: svt) { (response, error) in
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
 **svt** | **String** | The MyAccount security verification token | 

### Return type

**String**

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

