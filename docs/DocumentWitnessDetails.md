

# DocumentWitnessDetails


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** |  |  [optional] |
|**name** | **String** |  |  [optional] |
|**emailAddress** | **String** |  |  [optional] |
|**status** | [**StatusEnum**](#StatusEnum) |  |  [optional] |
|**isAuthenticationFailed** | **Boolean** |  |  [optional] |
|**isDeliveryFailed** | **Boolean** |  |  [optional] |
|**isViewed** | **Boolean** |  |  [optional] |
|**occupation** | **String** |  |  [optional] |
|**address** | **String** |  |  [optional] |
|**phoneNumber** | [**PhoneNumber**](PhoneNumber.md) |  |  [optional] |
|**formFields** | [**List&lt;DocumentFormFields&gt;**](DocumentFormFields.md) |  |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| NONE | &quot;None&quot; |
| NOT_COMPLETED | &quot;NotCompleted&quot; |
| COMPLETED | &quot;Completed&quot; |
| DECLINED | &quot;Declined&quot; |
| REVOKED | &quot;Revoked&quot; |
| EXPIRED | &quot;Expired&quot; |



