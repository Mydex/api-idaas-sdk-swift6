# IdentifiersAPI

All URIs are relative to *https://idp.mydexid.org*

Method | HTTP request | Description
------------- | ------------- | -------------
[**getIdentifierInvite**](IdentifiersAPI.md#getidentifierinvite) | **GET** /members/invite/{invite} | Fetch an invitation code and identifier auth data.
[**patchNotifyStatus**](IdentifiersAPI.md#patchnotifystatus) | **PATCH** /members/notify/status | Update the status of a notification.
[**postInviteStatus**](IdentifiersAPI.md#postinvitestatus) | **POST** /members/invite/status | Check the status of an invite.
[**postNotifyMemberViaIdentifier**](IdentifiersAPI.md#postnotifymemberviaidentifier) | **POST** /members/notify | Send a notification to a member via its identifier.
[**postStoreAndSendIdentifierInvite**](IdentifiersAPI.md#poststoreandsendidentifierinvite) | **POST** /members/invite | Store an invitation code and send notification.


# **getIdentifierInvite**
```swift
    open class func getIdentifierInvite(invite: String, completion: @escaping (_ data: GetInviteResponse?, _ error: Error?) -> Void)
```

Fetch an invitation code and identifier auth data.

Retrieves the invitation data for a given invite code.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let invite = "invite_example" // String | The invitation code

// Fetch an invitation code and identifier auth data.
IdentifiersAPI.getIdentifierInvite(invite: invite) { (response, error) in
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
 **invite** | **String** | The invitation code | 

### Return type

[**GetInviteResponse**](GetInviteResponse.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **patchNotifyStatus**
```swift
    open class func patchNotifyStatus(updateNotificationStatusRequestBody: UpdateNotificationStatusRequestBody? = nil, completion: @escaping (_ data: CreateIdentifierResponse?, _ error: Error?) -> Void)
```

Update the status of a notification.

Updates the status of a notification identifier.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let updateNotificationStatusRequestBody = UpdateNotificationStatusRequestBody(identifier: 123) // UpdateNotificationStatusRequestBody |  (optional)

// Update the status of a notification.
IdentifiersAPI.patchNotifyStatus(updateNotificationStatusRequestBody: updateNotificationStatusRequestBody) { (response, error) in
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
 **updateNotificationStatusRequestBody** | [**UpdateNotificationStatusRequestBody**](UpdateNotificationStatusRequestBody.md) |  | [optional] 

### Return type

[**CreateIdentifierResponse**](CreateIdentifierResponse.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **postInviteStatus**
```swift
    open class func postInviteStatus(inviteStatusRequestBody: InviteStatusRequestBody? = nil, completion: @escaping (_ data: InviteStatusResponse?, _ error: Error?) -> Void)
```

Check the status of an invite.

Checks the status of an invitation without modifying it.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let inviteStatusRequestBody = InviteStatusRequestBody(identifier: 123, appUrl: "appUrl_example", clientId: "clientId_example", conNid: "conNid_example", orgId: "orgId_example", projectId: "projectId_example", itemId: "itemId_example", type: "type_example") // InviteStatusRequestBody |  (optional)

// Check the status of an invite.
IdentifiersAPI.postInviteStatus(inviteStatusRequestBody: inviteStatusRequestBody) { (response, error) in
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
 **inviteStatusRequestBody** | [**InviteStatusRequestBody**](InviteStatusRequestBody.md) |  | [optional] 

### Return type

[**InviteStatusResponse**](InviteStatusResponse.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **postNotifyMemberViaIdentifier**
```swift
    open class func postNotifyMemberViaIdentifier(notifyMemberRequestBody: NotifyMemberRequestBody? = nil, completion: @escaping (_ data: CreateIdentifierResponse?, _ error: Error?) -> Void)
```

Send a notification to a member via its identifier.

Sends a notification (email or SMS) to a member using their identifier for authentication.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let notifyMemberRequestBody = NotifyMemberRequestBody(identifierAuth: IdentifierAuthObject(parentUuid: 123, appUrl: "appUrl_example", clientId: "clientId_example", conNid: "conNid_example", orgId: "orgId_example", projectId: "projectId_example", itemId: "itemId_example", type: "type_example"), messageEmail: "messageEmail_example", messageSms: "messageSms_example") // NotifyMemberRequestBody |  (optional)

// Send a notification to a member via its identifier.
IdentifiersAPI.postNotifyMemberViaIdentifier(notifyMemberRequestBody: notifyMemberRequestBody) { (response, error) in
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
 **notifyMemberRequestBody** | [**NotifyMemberRequestBody**](NotifyMemberRequestBody.md) |  | [optional] 

### Return type

[**CreateIdentifierResponse**](CreateIdentifierResponse.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **postStoreAndSendIdentifierInvite**
```swift
    open class func postStoreAndSendIdentifierInvite(inviteRequestBody: InviteRequestBody? = nil, completion: @escaping (_ data: GetInviteResponse?, _ error: Error?) -> Void)
```

Store an invitation code and send notification.

Stores an invitation code and sends an invitation to the member via their identifier.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let inviteRequestBody = InviteRequestBody(identifier: 123, appUrl: "appUrl_example", clientId: "clientId_example", conNid: "conNid_example", orgId: "orgId_example", projectId: "projectId_example", itemId: "itemId_example", type: "type_example", messageEmail: "messageEmail_example", messageSms: "messageSms_example") // InviteRequestBody |  (optional)

// Store an invitation code and send notification.
IdentifiersAPI.postStoreAndSendIdentifierInvite(inviteRequestBody: inviteRequestBody) { (response, error) in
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
 **inviteRequestBody** | [**InviteRequestBody**](InviteRequestBody.md) |  | [optional] 

### Return type

[**GetInviteResponse**](GetInviteResponse.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

