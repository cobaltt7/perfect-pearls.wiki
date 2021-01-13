```php
<?php
$design["title"]       = "[TITLE]";
$design["description"] = "[DESCRIPTION]";
$design["keywords"]    = "[KEYWORDS]";
$design["head"]        = "[HEAD]";
# Any other PHP here will be evaluated before the rest of the page starts being evaluated.
?>

[CONTENT]
```

[TITLE] and [DESCRIPTION] are self-explanatory.

[KEYWORDS] is a list of words describing the page, comma-delimited.

[CONTENT] is a mix of PHP and HTML code (although it can be one or the other as well) to be injected between the header and footer, inside a <main> and a .container.

[HEAD] is similar to [CONENT], except it will be injected at the end of the <head> HTML element.

There are default values for parameters:
```json
{
	"title": "Perfect Pearls - Results as perfect as pearls!",
	"description": "Scratch shop by @RedGuy7",
	"head": "",
	"keywords": "perfect, pearls, results, perfect pearls, order, shop, staff, free, fun, help, media, work, site, scratch, coding"
}
```

Regardless, all parameters are highly recommended (other than head).

[TITLE] and [KEYWORDS] are not printed as-defined, but are changed a bit. See examples:

```php
$design["title"]       = "Just another random page";
$design["keywords"]    = "a, bunch, of, keywords, I'm, too, lazy, to, think, of, any, right, now";
```

Will produce the following HTML tags (among others):

```html
...
<title>Just another random page | Perfect Pearls - Results as perfect as pearls!</title>
...
<meta name="keywords" content="a, bunch, of, keywords, I'm, too, lazy, to, think, of, any, right, now, perfect, pearls, results, perfect pearls, order, shop, staff, free, fun, help, media, work, site, scratch, coding">
...
```