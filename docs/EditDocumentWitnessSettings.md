

# EditDocumentWitnessSettings


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**authenticationType** | [**AuthenticationTypeEnum**](#AuthenticationTypeEnum) |  |  [optional] |
|**privateMessage** | **String** |  |  [optional] |
|**identityVerificationSettings** | [**IdentityVerificationSettings**](IdentityVerificationSettings.md) |  |  [optional] |
|**kbaSettings** | [**KbaSettings**](KbaSettings.md) |  |  [optional] |



## Enum: AuthenticationTypeEnum

| Name | Value |
|---- | -----|
| NONE | &quot;None&quot; |
| EMAIL_OTP | &quot;EmailOTP&quot; |
| ACCESS_CODE | &quot;AccessCode&quot; |
| SMSOTP | &quot;SMSOTP&quot; |
| ID_VERIFICATION | &quot;IdVerification&quot; |
| KBA | &quot;KBA&quot; |



