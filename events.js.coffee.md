### isClickOutsideElement

Determines whether a click event is outside of an element.

Example:

```
<div id="foobar">
  <a href="http://digitalopera.com">my link</a>
</div>
```

```coffeescript
$('#foobar').on 'click', (event) ->
  element = $('foobar a')
  window.digitalOpera.isClickOutsideElement(event, element)
```