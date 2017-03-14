# Usage

The most basic use of this tag helper is the following:

```html
<localize>
  Whatever text you want to localize here
</localize>
```

## This tag helper also provides several attributes that can be used.

### Overriding the generation of a resource to use
This can be done with two different attribute names, each having their own use case.

**Option 1**
```html
<localize resource-name="ResourceFileNameOrPath">Text to localize</localize>
```
You can use the `resource-name` attribute to pass the name of the resource file.
This will be passed as it's typed to the underlying [IHtmlLocalizer](https://docs.microsoft.com/en-us/aspnet/core/api/microsoft.aspnetcore.mvc.localization.ihtmllocalizer) which may point it to a resource file.
*NOTE: This would depend on the implementation of the underlying localize*

**Option 2**
```html
<localize resource-type="@typeof(MyClassName)">Text to localize</localize>
```
You can use the `resource-type` attribute to pass a class type which will be resolved by the underlying Resource Localizer.

### Disabling Html Encoding of text to be localized
```html
<localize html="true">Html content to be localized</localize>
```
You can use the `html` attribute to choose whether the content should be html encoded or not, this defaults to `false`
if no `html` attribute is used.

### Enable/Disable Trimming whitespace
Again there is two distinct ways to do this.

**Option 1**
```html
<localize trim="true">Text to localize</localize>
```
You can use the `trim` attribute to enable or disable trimming of whitespace at the beginning and the end of
the content. This defaults to `true`.
*NOTE: If the attribute `trimlines` is used, this attribute is ignored*

**Option 2**
```html
<localize trimlines="true">
Multiline text
  to localize
</localize>
```
You can use the `trimlines` if you have the need to trim each line for its beginning and ending whitespace.
This defaults to `false` as its not recommended to use if not necessary.
*NOTE: This overrides the previously mentioned `trim` attribute if it is set to `true`.

### Handling line endings
```html
<localize newline="NewLineHandling.Auto">
Text to 
localize
with psudo
different line
endings
</localize>
```
You can use the `newline` attribute to normalize eol or if the resource file line endings and view line endings isn't the same. *NOTE: the line endings are normalized on the text that are to be localized, but nothing is done with the already localized text*  
Possible values are as following:  
`NewLineHandling.Auto`:    this will use whatever is in `System.Environment.NewLine` as the newline (*default*)  
`NewLineHandling.Windows`: this will convert all line endings to CRLF (`\r\n`)  
`NewLineHandling.Unix`:    this will convert all line endings to LF (`\n`)  
`NewLineHandling.None`:    This will keep the line endings as they are.  

### Reuse an already inject IHtmlLocalizer/IViewLocalizer (v0.3.0+)

If you're already have injected a html/view localizer into the current view, you may reuse that localizer by passing it every call to the localize tag helper.
```html
@inject Microsoft.AspNetCore.Mvc.Localization.IViewLocalizer loc;

<localize localizer="@loc">
Text to localize
</localize>
```