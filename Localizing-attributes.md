# Usage

So you came to realize you also needed to localize your html attributes, then you came to the right place.
We also provide means to do this.
Let's say we want to localize the `alt` parameter on an icon. This is easy, just add:

```html
<img localize-alt="My Alternative localizable text" src="whatever.png" />
```

This can be used by for any attribute on any html element.
Unfortunately only basic localization is supported here, all text in the attribute will/should be html encoded.
There is currently no support for adding html in html attributes, and currently no plans to add it either.