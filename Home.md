# Welcome to the Localization.AspNetCore.TagHelpers wiki!

This libraries goal is to make working with localized content a little easier, by providing tag helpers you can use
instead of manually injecting IViewLocator/IHtmlLocalizer or IStringLocalizer in your view files.


## Usage

First you must include the necessary `addTagHelper` methods in a view file,
either in a common `_ViewImports.cshtml` file or in each View making use of the localize tag helpers.
To include the tag helpers in a view add the following:
```
@addTagHelper *, Localization.AspNetCore.TagHelpers
```
We also recommend adding a using statement for the `Localization.AspNetCore.TagHelpers` namespace
as that it where all tag helpers and theirs options are located.

This library provides the following tag helpers to use:

* To localize content you can use the two following tags/attributes
  * [[Localize using Tag]] tag helper
  * [[Localize using Attribute]] tag helper
* To localize attribute you can use the following
  * [[Localizing attributes]]

We have also provided means to add parameters to the localized content (not supported when localizing attributes).
To do this you may use the following:
```html
<localize>
  <parameter>First param</parameter>
  <parameter localize>Second parameter will be localized first</parameter>
  My {0} is not localized, but the {1} before this text is localized.
</localize>
```
This can also be used with the `localize` attribute e.g.
```html
<span localize>
  <parameter>First param</parameter>
  <parameter localize>Second parameter will be localized first</parameter>
  My {0} is not localized, but the {1} before this text is localized.
</span>
```

## Setting Global Options
To override the default options you can add the following to `Startup.cs` in the `ConfigureServices` method:

```cs
services.Configure<LocalizeTagHelperOptions>(options =>
{
  options.NewLineHandling = NewLineHandling.Unix;
  options.TrimWhitespace  = false;
});
```

Currently only New line handling and white space trimming is possible to be globally overridden.