So, you want to contribute? Great!
# File template
```php
<?php
$design["title"]       = "[TITLE]";
$design["description"] = "[DESCRIPTION]";
$design["keywords"]    = "[KEYWORDS]";
$design["head"]        = "[HEAD]";
?>

[CONTENT]
```
[TITLE] and [DESCRIPTION] are self-explanatory.
[KEYWORDS] is a list of words describing the page, comma-delimited.
[CONTENT] is a mix of PHP and HTML code (although it can be one or the other as well) to be injected between the header and footer, inside a <main> and a .container. Even if [CONTENT] starts with PHP code, a closing PHP tag (?>) MUST be present before any HTML or the page will not parse correctly. You can put more lines of PHP before that tag to have it evaluated before anything is printed out. Files containing PHP must NOT leave out a closing PHP tag (?>) at the end of the file.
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
Regardless, all parameters are highly recommended (other than head) and a file must include an opening (<?php or <?=) and closing (?>) PHP tag before [CONTENT] or else the page will not parse correctly.