
The module comes with a few helper macros. If you don't need them you can disable in the module's settings page.


## editlink

Renders a link to open the admin and edit the page passes. The link is visible only to users having the right to edit the page.

**Parameters**:

- target: the Page to edit in the admin
- text: text that appears on the link (default: `Edit`)
- class: CSS class (default: `edit-link`)
- targetAttr: the HTML target attribute (default: `_blank`)

```php
{* all parameters with default values: target Page, text to show, CSS class, target attribute *}
{editlink target => $page, text => 'Edit', class => 'edit-link', targetAttr => '_blank'}

{* Edit link for $p (ProcessWire page) *}
{editlink target => $p}
{editlink $p}

{* Edit link for the page with id 1050 *}
{editlink 1050}

{* Edit link for the current $page *}
{editlink}
```

The rendered link has no styling, you (the developer) should take care of this.

The macro can't be used as an n:macro.


## iff

An IF condition that sets a variable "$x" to the value of the condition. In the example below "$x" will be "$page->body", making easier to replace "body" if you need for example "title" instead.

```php
<div n:iff="$page->body">
    {$x|noescape}
</div>
```

```php
{iff $page->body}
    {$x|noescape}
{/iff}
```


## minify

Minifies markup by removing whitespace and optionally performs other tweaks. Can be applied partially to sections or individual HTML tags.

By default the macro removes whitespace between HTML tags that are not on the same line to handle situations like bold text followed by italic. This is a safe way to reduce the overall size of the markup.

**Experimental features**

If the parameter `true` is passed the macro will perform additional minifications, eg. removing quotes from attributes that has no spaces or removing default attributes like `type="text"`. According to the markup these tweaks can lead to undesired results so use it only on your own risk. For advanced minification check [ProCache](https://processwire.com/api/modules/procache/) (commercial) or [AIOM](http://modules.processwire.com/modules/all-in-one-minify/).

Applying as an n:macro:

```php
<div n:minify>
    ...
</div>
```

Applying as an inner macro to remove whitespace between `li` elements:

```php
<ul n:inner-minify>
    <li n:foreach="..."></li>
</div>
```

Applying to a region (whole layout in this example) and enabling experimental settings (by passing`true`):

```php
{minify true}
<!DOCTYPE html>
...
</html>
{/minify}
```


## page

If you need to switch to a page quickly, use the "page" macro. It accepts a page ID (or a selector). It automatically sets the "$p" variable too. Under the hood it uses the $pages->get() API command.


```php
<div n:page="1039">
    {$p->title}
</div>
```

```php
{page 'template=home'}
    {$p->title}
{/page}
```


## pages

Simlar to the "page" filter but returns a PageArray (loaded to "$pArr") instead of a single page. Under the hood it uses the $pages->find() API command.


```php
<ul n:pages="'template=basic-page,limit=10'" n:inner-foreach="$pArr as $p">
    <li>{$p->title}</li>
</ul>
```

```php
{pages 'template=basic-page,limit=10'}
<ul n:inner-foreach="$pArr as $p">
    <li>{$p->title}</li>
</ul>
{/pages}
```


## setvar

This is an alternative to the built-in "var" macro and allows setting a variable "inline", that is, adding to a tag for example.

```php
<div n:setvar="url,$p->url">
    {$url}
</div>
```