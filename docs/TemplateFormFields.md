

# TemplateFormFields


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** |  |  [optional] |
|**formFieldId** | **String** |  |  [optional] |
|**fieldType** | **String** |  |  [optional] |
|**type** | **String** |  |  [optional] |
|**value** | **String** |  |  [optional] |
|**font** | **String** |  |  [optional] |
|**isRequired** | **Boolean** |  |  [optional] |
|**isReadOnly** | **Boolean** |  |  [optional] |
|**lineHeight** | **Integer** |  |  [optional] |
|**fontSize** | **Integer** |  |  [optional] |
|**fontHexColor** | **String** |  |  [optional] |
|**isUnderLineFont** | **Boolean** |  |  [optional] |
|**isItalicFont** | **Boolean** |  |  [optional] |
|**isBoldFont** | **Boolean** |  |  [optional] |
|**groupName** | **String** |  |  [optional] |
|**label** | **String** |  |  [optional] |
|**placeholder** | **String** |  |  [optional] |
|**validationtype** | [**ValidationtypeEnum**](#ValidationtypeEnum) |  |  [optional] |
|**validationCustomRegex** | **String** |  |  [optional] |
|**validationCustomRegexMessage** | **String** |  |  [optional] |
|**dateFormat** | **String** |  |  [optional] |
|**timeFormat** | **String** |  |  [optional] |
|**imageInfo** | [**ImageInfo**](ImageInfo.md) |  |  [optional] |
|**attachmentInfo** | [**AttachmentInfo**](AttachmentInfo.md) |  |  [optional] |
|**editableDateFieldSettings** | [**EditableDateFieldSettings**](EditableDateFieldSettings.md) |  |  [optional] |
|**dropdownOptions** | **List&lt;String&gt;** |  |  [optional] |
|**bounds** | [**Rectangle**](Rectangle.md) |  |  [optional] |
|**pageNumber** | **Integer** |  |  [optional] |
|**conditionalRules** | [**List&lt;ConditionalRule&gt;**](ConditionalRule.md) |  |  [optional] |
|**dataSyncTag** | **String** |  |  [optional] |
|**textAlign** | [**TextAlignEnum**](#TextAlignEnum) |  |  [optional] |
|**textDirection** | [**TextDirectionEnum**](#TextDirectionEnum) |  |  [optional] |
|**characterSpacing** | **Float** |  |  [optional] |
|**characterLimit** | **Integer** |  |  [optional] |
|**hyperlinkText** | **String** |  |  [optional] |
|**backgroundHexColor** | **String** |  |  [optional] |
|**tabIndex** | **Integer** |  |  [optional] |
|**formulaFieldSettings** | [**FormulaFieldSettings**](FormulaFieldSettings.md) |  |  [optional] |
|**numberFormatSettings** | [**NumberFormatSettings**](NumberFormatSettings.md) |  |  [optional] |
|**currencyFormatSettings** | [**CurrencyFormatSettings**](CurrencyFormatSettings.md) |  |  [optional] |
|**customFormatSettings** | [**CustomFormatSettings**](CustomFormatSettings.md) |  |  [optional] |
|**formulaFormatType** | [**FormulaFormatTypeEnum**](#FormulaFormatTypeEnum) |  |  [optional] |
|**resizeOption** | [**ResizeOptionEnum**](#ResizeOptionEnum) |  |  [optional] |
|**allowEditFormField** | **Boolean** |  |  [optional] |
|**allowDeleteFormField** | **Boolean** |  |  [optional] |
|**collaborationSettings** | [**CollaborationSettings**](CollaborationSettings.md) |  |  [optional] |
|**isMasked** | **Boolean** |  |  [optional] |
|**isDefaultValueRequired** | **Boolean** |  |  [optional] |



## Enum: ValidationtypeEnum

| Name | Value |
|---- | -----|
| NONE | &quot;None&quot; |
| NUMBERS_ONLY | &quot;NumbersOnly&quot; |
| EMAIL_ADDRESS | &quot;EmailAddress&quot; |
| CURRENCY | &quot;Currency&quot; |
| CUSTOM_REGEX | &quot;CustomRegex&quot; |
| CUSTOM_FORMAT | &quot;CustomFormat&quot; |



## Enum: TextAlignEnum

| Name | Value |
|---- | -----|
| LEFT | &quot;Left&quot; |
| CENTER | &quot;Center&quot; |
| RIGHT | &quot;Right&quot; |



## Enum: TextDirectionEnum

| Name | Value |
|---- | -----|
| LTR | &quot;LTR&quot; |
| RTL | &quot;RTL&quot; |



## Enum: FormulaFormatTypeEnum

| Name | Value |
|---- | -----|
| NONE | &quot;None&quot; |
| NUMBER | &quot;Number&quot; |
| DATE_TIME | &quot;DateTime&quot; |
| CURRENCY | &quot;Currency&quot; |



## Enum: ResizeOptionEnum

| Name | Value |
|---- | -----|
| GROW_VERTICALLY | &quot;GrowVertically&quot; |
| GROW_HORIZONTALLY | &quot;GrowHorizontally&quot; |
| GROW_BOTH | &quot;GrowBoth&quot; |
| FIXED | &quot;Fixed&quot; |
| AUTO_RESIZE_FONT | &quot;AutoResizeFont&quot; |



